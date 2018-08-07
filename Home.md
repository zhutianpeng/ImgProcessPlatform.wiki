## 在本项目进行过程中学到了：
## 1. js断点调试
![js断点调试](http://p31om3mns.bkt.clouddn.com/js%E6%96%AD%E7%82%B9%E8%B0%83%E8%AF%951.png)
![js断点调试2](http://p31om3mns.bkt.clouddn.com/js%E6%96%AD%E7%82%B9%E8%B0%83%E8%AF%952.png)

## 2. Linux环境下查看activeMQ的日志

`~/apache-activemq-5.15.4/data`

`tail -f activemq.log`


## 3. bug “WebSocket is already in CLOSING or CLOSED state” ：
#### 问题：
这个问题是由于activemq的最大frame_size超过引起的，现象是每次只能传输6,7张图片就会自动断开webSocket的连接  
通过查看activeMQ的日志可知报错信息如下：  
_org.apache.activemq.transport.stomp.ProtocolException: The maximum command length was exceeded_  
#### 解决方案：
[修改stomp.js里面的 MAX_FRAME_SIZE](https://stackoverflow.com/questions/41770194/stomp-web-socket-with-activemq-maximum-frame-size-error)
![stomp.js修改](http://p31om3mns.bkt.clouddn.com/2018-08-07_141540.jpg)

## 4.pycharm的远程调试工具
本项目代码大多在服务器端运行，使用pycharm的远程连接工具较为简单的完成调试功能，配置如下:  
![pycharm1](http://p31om3mns.bkt.clouddn.com/pycharm%E8%BF%9C%E7%A8%8B%E8%BF%9E%E6%8E%A5%E9%85%8D%E7%BD%AE1.jpg)  
![pycharm2](http://p31om3mns.bkt.clouddn.com/pycharm%E8%BF%9C%E7%A8%8B%E8%BF%9E%E6%8E%A5%E9%85%8D%E7%BD%AE2.jpg)  
![pycharm3](http://p31om3mns.bkt.clouddn.com/pycharm%E8%BF%9C%E7%A8%8B%E8%BF%9E%E6%8E%A5%E9%85%8D%E7%BD%AE3.jpg)  
![pycharm4](http://p31om3mns.bkt.clouddn.com/pycharm%E8%BF%9C%E7%A8%8B%E8%BF%9E%E6%8E%A5%E9%85%8D%E7%BD%AE4.jpg)  
出问题是看看Path Mapping是不是在服务器上的项目地址（不能是本地地址）  

## 5.(工具)redis客户端可视化软件
RedisDesktopManager