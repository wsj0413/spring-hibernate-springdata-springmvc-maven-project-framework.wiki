这个项目放在本地运行，总是报akka类找不到的错误信息，于是更改了一下配置，才跑起来：
1：把akka的相关信息注释掉，具体位置在POM文件、web.xml、MailSenderActorImpl实现类里；
2：applicationContext-properties.xml如果报错，改成绝对路径；
3：没有必要搭建mongodb环境
