spring session redis

# 正常我们的http session 是通过request.getSession() 获取的，如果我们想要从redis获取 session，就需要包装 request 重写 getSession方法

# DispatcherType 介绍
>public enum DispatcherType {
    FORWARD,
    INCLUDE,
    REQUEST,
    ASYNC,
    ERROR
}

>tomcat请求的不同类型，（比如FilterRegistrationBean ，ServletRegistrationBean）的setDispatcherTypes方法：意思是为不同的请求类型准备servlet和 filter(比如后台报错，发送error类型的请求/error，不会经过我们filter)
