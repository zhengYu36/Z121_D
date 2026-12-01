# Z121_D

`Z121_D` 是一个以 **Java 后端技术学习与实践** 为主的示例仓库。项目以传统 **SSM（Spring + Spring MVC + MyBatis）** 的 Maven Web 工程为骨架，同时收录了 **23 种设计模式**、数据结构与算法、Shiro 权限认证、Spring 源码、常用工具类，以及 MongoDB / ZooKeeper / MQTT / Modbus 等中间件与硬件通讯的练习代码。

各模块相对独立，大量类都带有 `main` 方法，可以直接单独运行学习。

## 技术栈

| 分类 | 技术 / 版本 |
| --- | --- |
| 基础环境 | Java 8、Maven、Servlet 2.5（war 包，输出 `z121_d.war`） |
| Web 框架 | Spring 4.1.5.RELEASE（core / webmvc / context / aop / tx / jdbc）、Spring MVC |
| 持久层 | MyBatis 3.2.1、mybatis-spring 1.2.0、MySQL Connector 5.1.29、PageHelper 5.1.11 |
| 安全与缓存 | Apache Shiro（core 1.4.2、spring / web / ehcache 1.3.2）、Ehcache 2.10.6 |
| 常用库 | Lombok 1.18.8、Jackson 2.9.7、Hibernate Validator 6.0.9、commons-lang3 3.9、Guava 31.0.1、PDFBox 1.8.8、proj4j 0.1.0 |
| 中间件 / 通讯 | ActiveMQ 5.14.2、MongoDB Java Driver 3.12.5、ZooKeeper 3.4.8、Eclipse Paho MQTT 1.0.2、JSSC 2.8.0、SQLite JDBC 3.7.2 |
| 构建 / 测试 | mybatis-generator-maven-plugin 1.3.7、JUnit 4.11、Log4j 1.2.17 |

## 目录结构

```
Z121_D
├── pom.xml
├── src
│   ├── main
│   │   ├── java/com/zy
│   │   │   ├── controller/        Spring MVC 控制器
│   │   │   ├── service/           业务服务与 Spring 上下文工具
│   │   │   ├── dao/               MyBatis Mapper 接口（UserDao）
│   │   │   ├── com/zy/mapper/     MyBatis Generator 生成的 Mapper 示例
│   │   │   ├── entity/            实体类
│   │   │   ├── requestparam/      请求参数对象与参数校验
│   │   │   ├── realms/            Shiro Realm（认证 / 授权）
│   │   │   ├── interceptor/       MyBatis 插件拦截器示例
│   │   │   ├── demo/              数据结构与算法练习
│   │   │   ├── springsource/      Spring 源码学习
│   │   │   ├── test/              MongoDB / ZooKeeper / Spring 入口示例
│   │   │   ├── utils/             工具类（微信、GPS、校验等）
│   │   │   ├── pdf/               PDF 解析
│   │   │   └── designModel*       设计模式练习（共 23 种）
│   │   ├── resources
│   │   │   ├── application.xml    Spring 核心 + MyBatis + Shiro 配置
│   │   │   ├── springmvc.xml      Spring MVC 配置
│   │   │   ├── mybatis/           MyBatis 主配置
│   │   │   ├── mapper/            MyBatis 映射文件
│   │   │   ├── properties/        数据库连接配置（jdbc.properties）
│   │   │   ├── shiro.ini          Shiro 入门配置
│   │   │   ├── ehcache.xml        缓存配置
│   │   │   ├── generatorConfig.xml MyBatis Generator 配置
│   │   │   └── log4j.properties    日志配置
│   │   └── webapp
│   │       ├── WEB-INF/web.xml     Web 应用入口配置
│   │       ├── WEB-INF/view/       JSP 视图页面
│   │       ├── index.jsp / login.jsp
│   └── test/java
│       ├── com/zy/mqtt/           MQTT 客户端 / 服务端示例
│       ├── com/tcb/modbus/        Modbus RTU 串口通讯示例
│       ├── com/zy/shiro/          Shiro 入门示例
│       ├── com/zy/junit/          JUnit / NIO 示例
│       └── com/zy/demo/           并发、注解等测试
└── target/                        构建输出（已被 .gitignore 忽略）
```

## 模块说明

### 1. SSM Web 基础模块

- **`controller`**：`UserController` 演示 MyBatis 增删改查与 PageHelper 分页；`User2Controller` 演示 `@RestController` 返回 JSON；`ValidController` 用于微信公众平台 URL 校验；`ShiroController` 处理 Shiro 登录；`BaseController` 为控制器基类。
- **`service`**：`UserService` 调用 DAO 完成用户业务；`TaskServices` 演示 `@Async` 异步任务；`SpringContextHolder` 以静态方式获取 Spring 容器中的 Bean。
- **`dao` / `mapper`**：`UserDao` 为手写 MyBatis 接口；`com.zy.mapper.FeeBaseMapper` 与 `entity.FeeBase` 为 MyBatis Generator 生成的示例。
- **`entity`**：`User`、`FeeBase`、`MHandleProphasePlan`（物料管理·前期计划）等实体。
- **`requestparam`**：`UserParamVo` 结合 Hibernate Validator 演示 `@NotBlank`、`@Email` 参数校验。
- **`interceptor`**：基于 MyBatis `Interceptor` 的 SQL 插件示例（当前大部分为注释状态）。
- 相关配置：`application.xml`（Spring + MyBatis + 事务 + Shiro）、`springmvc.xml`（注解驱动、视图解析、文件上传）、`web.xml`（DispatcherServlet、编码过滤器、Shiro 过滤器、微信 Servlet）。

### 2. Shiro 安全认证模块

- `realms/MyRealm`：实现认证与授权逻辑，角色与用户信息来自 `UserDao`。
- `application.xml` 中配置了 `SecurityManager`、`EhCacheManager`、`ShiroFilter`，登录页为 `login.jsp`，未登录请求统一拦截。
- `webapp/WEB-INF/view/` 下提供 `admin.jsp`、`error.jsp`、`logout.jsp` 等页面。
- 另有 `shiro.ini` 与 `src/test/java/com/zy/shiro` 下的入门级示例，便于脱离 Web 环境理解 Shiro。

### 3. 设计模式模块（designModel*）

按编号分包收录了 GoF 23 种设计模式的练习代码（工厂模式的三种写法单独成包）：

| 包名 | 设计模式 | 包名 | 设计模式 |
| --- | --- | --- | --- |
| `designModel1of11` | 简单工厂模式 | `designModel13` | 策略模式 |
| `designModel1of22` | 多个工厂方法模式 | `designModel14` | 模板方法模式 |
| `designModel1of33` | 静态工厂方法模式 | `designModel15` | 观察者模式 |
| `designModel2` | 抽象工厂模式 | `designModel16` | 迭代器模式 |
| `designModel3` | 单例模式 | `designModel17` | 责任链模式 |
| `designModel4` | 建造者模式 | `designModel18` | 命令模式 |
| `designModel5` | 原型模式 | `designModel19` | 备忘录模式 |
| `designModel6` | 适配器模式 | `designModel20` | 状态模式 |
| `designModel7` | 装饰器模式 | `designModel21` | 访问者模式 |
| `designModel8` | 代理模式 | `designModel22` | 中介者模式 |
| `designModel9` | 外观模式 | `designModel23` | 解释器模式 |
| `designModel10` | 桥接模式 | `designModel11` | 组合模式 |
| `designModel12` | 享元模式 | | |

### 4. 数据结构与算法练习（demo）

- `StackDemo` / `QueueDemo`：基于数组实现栈与队列。
- `RecursionDemo`：递归阶乘。
- `tree/BinarySearchTree`、`tree/Tree`、`tree/Node`：二叉搜索树。
- `DictEntry` / `DictTest`：枚举实现数据字典（code / name 互转）。
- `Demo22`：Java 8 Stream / Lambda 集合操作。
- `CoordinateTrans`：基于 proj4j 的西安 80 坐标系转 WGS84 坐标示例。

### 5. Spring 源码学习（springsource）

- `springsource/flow` 下的 `BeanDemo`、`ZyBemo`、`ZyImp` 等演示 Bean 定义、接口实现与初始化流程。
- `test/SpringSource` 通过 `AnnotationConfigApplicationContext` 手动加载容器，用于跟踪 Spring 源码执行路径。

### 6. 工具类（utils）

- **微信公众平台接入**：`SHA1`、`SignUtil`、`WXPublicUtils`、`AesException`、`EastnetServlet`（`/servlet/wx.do` 的 GET/POST 校验）。
- **坐标转换**：`Gps`、`PositionUtil`（WGS84 / GCJ-02 / BD-09 互转）、`CoordinateTrans`（西安 80 → WGS84）。
- **其他**：`ValidateUtil`、`SpringBeanUtil`。

### 7. PDF 文档解析（pdf）

- `PdfboxUtil`：使用 Apache PDFBox 提取 PDF 文本并输出。
- `ExtractText`：Spire.PDF 示例（依赖未引入，当前为注释状态）。

### 8. 中间件与硬件通讯示例

- **MQTT**（`src/test/java/com/zy/mqtt`）：基于 Eclipse Paho 的 `ClientMQTT`、`ServerMQTT`、`PushCallback` 发布/订阅示例。
- **Modbus RTU**（`src/test/java/com/tcb/modbus`）：基于 modbus4j + JSSC 的串口通讯工具类（对应依赖在 `pom.xml` 中已注释，需要时自行开启）。
- **MongoDB**（`test/MongoDBJDBC`）：连接、插入、查询、更新、删除文档示例。
- **ZooKeeper**（`test/ZookeeperDemo`）：节点创建、监听等基础操作示例。
- `pom.xml` 中还引入了 ActiveMQ、SQLite 等依赖，可按需扩展。

### 9. 测试与并发

- `src/test/java/com/zy/junit`：JUnit 测试、NIO `FileChannel` 读写示例。
- `VolatileDemo`：`volatile`、对象锁 / 类锁 / 方法锁演示。
- `TestDataAnno`：自定义注解测试。

## 配置文件说明

| 文件 | 说明 |
| --- | --- |
| `src/main/resources/properties/jdbc.properties` | MySQL 连接信息，运行前请按本地环境修改 |
| `src/main/resources/application.xml` | Spring 核心、数据源、MyBatis、事务、Shiro 配置 |
| `src/main/resources/springmvc.xml` | Spring MVC 组件扫描、视图解析、文件上传配置 |
| `src/main/resources/mybatis/mybatis-config.xml` | MyBatis 全局配置 |
| `src/main/resources/mapper/*.xml` | SQL 映射文件 |
| `src/main/resources/generatorConfig.xml` | MyBatis Generator 代码生成配置 |
| `src/main/resources/ehcache.xml` | Ehcache 缓存策略 |
| `src/main/resources/log4j.properties` | 日志输出配置 |

## 构建与运行

1. 环境要求：JDK 8、Maven 3.x、Tomcat（Spring 4.x，建议 Tomcat 8/9）、MySQL 5.x。
2. 修改 `properties/jdbc.properties` 中的数据库连接信息，并准备好对应数据库与数据表。
3. 构建 war 包：

   ```bash
   mvn clean package
   ```

   构建成功后得到 `target/z121_d.war`。

4. 将 war 部署到 Tomcat，访问 `http://localhost:8080/z121_d/`。
5. 使用 MyBatis Generator 生成 Mapper / 实体类：

   ```bash
   mvn mybatis-generator:generate
   ```

> 说明：部分示例依赖本地中间件或硬件环境（如 MongoDB、ZooKeeper、MQTT Broker、串口设备），运行前请先启动对应服务或按需开启 `pom.xml` 中注释的依赖；部分代码为学习过程中的注释保留，属于正常现象。

## 说明

本项目主要用于个人学习与知识梳理，覆盖从 SSM 基础、权限认证、设计模式，到中间件接入、硬件通讯和源码阅读等多个方向。仓库中的示例代码以「可理解、可单独运行」为目标，会持续补充和整理。

## 更新记录

- 2024-08-01：重新梳理项目结构，恢复代码整理与提交（dev 分支）。
