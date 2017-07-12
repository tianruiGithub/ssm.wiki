****搭建SSM框架****
一、JDK配置
 1. 到官网下载jdk1.8,官网地址：http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html，
    选择“Windows x64”下载。
 2. 安装jdk,安装地址默认即可。
 3. 配置环境变量，右键打开“我的电脑”->“属性”->“高级系统设置”->“环境变量”。
    （1）新建系统变量“CLASSPATH”,变量值为“.;C:\Program Files\Java\jdk1.8.0_121”；
    （2）在系统变量“path”中，追加变量值“C:\Program Files\Java\jdk1.8.0_121\bin;C:\Program Files\Java\jdk1.8.0_121\jre\bin;”
        （注意path变量值末尾没有“;”的话先加上）
 4. 按“win+r”,输入“cmd”指令，输入“java -version” 和 “javac”,来测试jdk是否配置成功。



