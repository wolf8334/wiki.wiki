<font size=5>
前些日子，因为项目上需要，研究了一下关于nginx和tomcat做负载均衡的东西。  
虽然这些东西网上大把，但是觉得自己验证过的还是靠谱一些。先占个位置，回头有空了把详细过程记录下来。  
原料:nginx最新版，tomcat7 or tomcat8，nginx-sticky module。建议Linux环境，windows下我不想折腾这些，windows下我只想休息。

 
我的实验环境是CentOS 6.5 x64，JDK 1.8，Nginx 1.11.8。要求结果，是能够通过nginx的转发，达到负载均衡和会话管理的效果。当某一个tomcat异常终止后，能够将用户针对Load Balance IP的访问分发到其他节点上，并且不影响业务开展。  
首先，需要厘清整个HTTP请求访问分发的过程。  


简单的说，访问首先被浏览器发送到Nginx上，nginx根据upstream的配置，将请求分发到其中某一台机器上。upstream的配置可以有很多，例如ip_hash,sticky,weight等，具体信息请自行百度。如果upstream的一个节点宕机了，那么nginx会在分发的过程中检测到，并且把此请求转发到下一个节点上。如果根据配置，没有更多可以转发的节点，那么nginx会根据conf里的错误页面配置，把错误页面返回给用户。  


下面再说说tomcat。  
tomcat方面，每个实例都会有一个会话管理器。默认情况的会话管理器是StandardManager，这个会话管理器是一个SESSIONS.ser文件。例如我服务器上的这个，/root/cluster/tomcat2/work/Catalina/localhost/ROOT/SESSIONS.ser。这个ser文件中包含了当前tomcat实例的所有session信息，不共享，也不能共享。文件是作为应用的缓存存在，存放在work目录下。除此之外，还可以使用DeltaManager或者BackupManager来做广播或者点对点备份，也可以使用PersistenceManager加上FileStore或者JDBCStore来持久化到文件或数据库。除了默认的配置以外，剩下几种都可以用于集群的配置，**毕竟集群的关键要素就是session共享**。任何途径都可以共享会话，文件、数据库、广播、P2P等。 


下面开始配置集群。首先要编译一下nginx，在Linux下的nginx是没有编译好的发行版给你的，要自己configure和make。根据[tomcat的官方集群文档](http://tomcat.apache.org/tomcat-8.0-doc/cluster-howto.html)，前端LB的会话模式要设为sticky。于是我们要下一个[nginx的sticky模块](https://bitbucket.org/nginx-goodies/nginx-sticky-module-ng) 。这个模块的作用是以sticky mode管理nginx的会话。具体编译和安装的细节就不多说了，大体上说一下吧。首先给系统装好gcc和make，最好把g++也装一下。如果需要url_rewrite的话，要装一下PCRE。如果需要使用ssl的话，那么要装一下zlib。同时，如果启用ssl的话，需要修改nginx-sticky的源码。修改方法[在这里](https://bitbucket.org/nginx-goodies/nginx-sticky-module-ng/issues/26/not-compile-nginx-1112)。修改好以后，使用--add-module=的方式把模块添加进去，再make和make install把nginx编译安装好。当然，启用ssl的时候，系统也要安装openssl，这个不要忽略。


**2017年2月23日更新，有的系统不具备openssl-devel，但是nginx默认又需要，这个时候可以退回早前一点版本的nginx，比如1.10以前的。那时候nginx没有使用系统的头文件。**


安装好以后，我们来配置tomcat集群。tomcat集群的配置细节可以参考上面的官方文档，我选几个重要的点讲解一下。首先，集群会通过228.0.0.4的45564端口进行广播。其次，系统需要配一个本地地址，请不要写成127.0.0.1，这是本地回环地址。tomcat实例用于接收广播请求的端口是4000到4100之间，tomcat能够以Machine的思维方式去逐个匹配端口，但是请不要占用。  

其次，请在server.xml里把Cluster段的配置改成下面这个。
      <Cluster className="org.apache.catalina.ha.tcp.SimpleTcpCluster"
                 channelSendOptions="8">

          <Manager className="org.apache.catalina.ha.session.DeltaManager"
                   expireSessionsOnShutdown="false"
                   notifyListenersOnReplication="true"/>

          <Channel className="org.apache.catalina.tribes.group.GroupChannel">
            <Membership className="org.apache.catalina.tribes.membership.McastService"
                        address="228.0.0.4"
                        port="45564"
                        frequency="500"
                        dropTime="3000"/>
            <Receiver className="org.apache.catalina.tribes.transport.nio.NioReceiver"
                      address="auto"
                      port="4000"
                      autoBind="100"
                      selectorTimeout="5000"
                      maxThreads="6"/>

            <Sender className="org.apache.catalina.tribes.transport.ReplicationTransmitter">
              <Transport className="org.apache.catalina.tribes.transport.nio.PooledParallelSender"/>
            </Sender>
            <Interceptor className="org.apache.catalina.tribes.group.interceptors.TcpFailureDetector"/>
            <Interceptor className="org.apache.catalina.tribes.group.interceptors.MessageDispatch15Interceptor"/>
          </Channel>

          <Valve className="org.apache.catalina.ha.tcp.ReplicationValve"
                 filter=""/>
          <Valve className="org.apache.catalina.ha.session.JvmRouteBinderValve"/>

          <Deployer className="org.apache.catalina.ha.deploy.FarmWarDeployer"
                    tempDir="/tmp/war-temp/"
                    deployDir="/tmp/war-deploy/"
                    watchDir="/tmp/war-listen/"
                    watchEnabled="false"/>

          <ClusterListener className="org.apache.catalina.ha.session.ClusterSessionListener"/>
        </Cluster>
      

其中的Deployer段可以不改，这是热部署用的，只要你不去打开watchEnable就没事。  


此外，还有一个最容易忽略的地方，需要在你的应用的web.xml里加一个标记，`<distributable/>`。这个标记可以加在任意位置，但是必须加在顶级。也就是和其他类似filter、servlet等标签放在平级。  

上述内容配置完毕后，还要记得，访问的时候要通过Load Balance IP访问，而不要通过具体实例的tomcat url访问。当某个实例宕机以后，需要nginx来进行转发，直接访问具体实例是不能转发的，毕竟tomcat都已经defunct了，哪还能起来招呼你。  

总结一下。  


1. 编译nginx和nginx-sticky-module。记得按需添加PCRE和zlib、openssl。  
2. 部署tomcat，修改conf/server.xml。  
3. 部署应用，在web.xml中加入`<distributable/>`。  
4. 依次启动tomcat，至少等第一个tomcat启动完毕以后再启动剩余的tomcat，确保有一个容器可以接受其他容器的membership请求。
</font>