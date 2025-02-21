Welcome to the review wiki!
## 1.短信登陆

> redis的共享session应用

#### 1.短信登陆的业务流程


注册，登录完之后会再发一个请求，利用session查询当前用户是否存在，然后存在本地（ThreadLocal）

#### 2.发送验证码

1.@slf4j注解：记录日志

2.使用sssion保存，调用第三方api完成发送功能



#### 3.短信验证码登录和注册

1.if反向验证，避免验证码嵌套

2.使用mybatis-plus进行数据库查询操作（srvice接口里面的lambda方法）

```
User user = lambdaQuery().eq(User::getPhone, phone).one();
```



#### 4.检验登录状态

1.拦截器进行登录状态的拦截（不能每一个controller都进行一次拦截），拦截器进行全局拦截（进入controller之前进行拦截），将拦截到的信息保存到ThreadLocal(线程安全，每个线程相互不干扰)

2.session是保存在tomcat服务器中的，为了使得服务器的压力尽可能的小，使用UserDTO对象





#### 5.集群session的共享问题

**问题：**

多台tomcat服务器之间的并不共享session存储空间，切换到不同的服务器数据丢失

**替代方案应该满足的：**

1.数据共享

2.内存存储

3.key,value结构（session和redis都是键值对结构）



#### 6.redis代替session


1.每一个不同的手机号要有自己的key（手机号作为key）

2.redis中存储对象使用Hash，更方便，内存占用也更少

3.验证码的key是手机号，用户信息的key是一个随机的token，会返回给客户端

4.token放在sessionStorage，前端将token作为请求头authorization放入请求中，以后所有请求都有token（所以token不要使用手机号）


5.检验登录状态发现用户一直活跃，要去更新token过期时间

#### 7.基于redis实现共享session登录

1.key前面拼接上业务前缀，区分方便,常量类，设置过期时间

```java
stringRedisTemplate.opsForValue().set(LOGIN_CODE_KEY + phone,code,LOGIN_CODE_TTL, TimeUnit.MINUTES)
```

2.生成的token使用hutool包下的UUID，对象使用Hash，直接使用putAll方法，对象转为HashMap

3.LoginInterceptor类的对象是我们自己手动new出来的（不是通过@Component之类的注解交给了IOC容器进行管理），所以在LoginInterceptor类中的stringRedisTemplate只能通过构造函数注入（不是Spring创建的对象）

4.取出对应key的所有哈希：stringRedisTemplate.opsForHash().entries(token)

5.BeanUtil的copy方法以及转换为Map,以及Map转换回去的方法

6.spring3.0以上的版本，redis的配置： spring:data:redis


7.StringRedisTemplate要求存到redis的数据都是<String,String>类型的，哈希当中的键值对也是，都是字符串

8.拦截器优化：

访问不需要登录就可以看的页面，过期时间不会刷新的，也会导致登录失效，再加拦截器（只要你登陆了，看不用登录的网页，也会给你刷新时间，因为会拦截一切），拦截一切路径，查询用户，保存threadLocal，刷新有效期，第二个拦截器只需要查询threadLocal有没有就行

9.order是拦截器执行顺序，越大执行优先级越低

```java
registry.addInterceptor(new RefreshInterceptor(stringRedisTemplate)).addPathPatterns("/**").order(0);
```

