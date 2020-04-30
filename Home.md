# 医院预约挂号微信小程序

## 简介

> 一个简单的医院预约挂号管理系统。包括 小程序、web管理系统、服务端。

本项目基于[轻量级脚手架](https://github.com/YuJian95/base-service)，学习本项目前, 可先查看原项目相关文档。

如对你有所帮助，麻烦请 **star**、 **watch**、 **fork**，一键三连支持一下！

- [服务端](https://github.com/YuJian95/hospital-service)
- [小程序端](https://gitee.com/yyyangyx/appointment-wxapp)
- [web管理系统](https://gitee.com/yyyangyx/appointment-admin)

### 主要技术

- `Spring boot + Mybatis` ： 实现基于 RESTful 的前后端分离架构。
- `Spring Security + JWT` ： 实现基于角色的动态权限管理。
- `Mybatis generator` ： 逆向生成相关实体类与配置文件，并且添加了相关 Swagger 注释。
- `Knife4j` ： 基于 Swagger + bootstrap 的 API 文档工具。 
- `阿里云短信服务` : 实现短信发送功能。
- `七牛云文件存储服务`: 取代自建的FTP图片服务器，实现图片存储便宜稳定。
- `Lombok` ： 减少了冗余的 Getter / Setter 代码。
- `Redis` ：实现二级缓存，提高响应速度。