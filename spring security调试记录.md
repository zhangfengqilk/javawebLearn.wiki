#  spring security 调试记录

### 1 	登录成功后如何跳转到指定页面

```
.authorizeRequests()
.antMatchers("/", "/home")
.permitAll()
.anyRequest()
.authenticated()
.and()
.formLogin()
.loginPage("/login")
.defaultSuccessUrl("/hello") //添加这句话就能转到指定的页面
.permitAll()
.and()
.logout()
.permitAll();
```

###  2 	登录成功后如何自定义返回json

```
public class MySuccessHandler implements AuthenticationSuccessHandler 
{    
	@Override    
	public void onAuthenticationSuccess(HttpServletRequest httpServletRequest, HttpServletResponse httpServletResponse, Authentication authentication) throws IOException, ServletException 
	{       
        String json="{\"code\":0 ,\"desc\":\"成功\"}";
        httpServletResponse.setContentType("application/json;charset=UTF-8");
        httpServletResponse.getWriter().write(json);    
    }
}
```

​		首先实现AuthenticationSuccessHandler这个类的接口，然后在接口中的response中写入要返回的字符串

```
.authorizeRequests() 
//.mvcMatchers("/hello")
.hasRole("A") //
.mvcMatchers("/hello")
.hasRole("B") 
.antMatchers("/", "/home" )
.permitAll() 
.anyRequest()
.authenticated() 
.and() 
.formLogin() 
.loginPage("/login") 
//.successForwardUrl("/hello")//转发成功后的url 
//.failureForwardUrl("/hello")//转发失败后的URL 
//.failureUrl("/error")//重定向失败url 
//.defaultSuccessUrl("/hello")//重定向成功url 
.successHandler(new MySuccessHandler())//自定义成功处理器 
.failureHandler(new MyFailureHandler())//自定义失败的处理器 
.permitAll() .and() .logout() 
//.logoutUrl("/login") 
//.logoutSuccessUrl("")//重定向登出的url 
//.logoutSuccessHandler(new MylogoutSuccessHandler()) 
.permitAll(); 
//.and()
//.exceptionHandling() 
//.accessDeniedHandler(new MyAccessDeniHandler());
```

###  3   URL配置角色

###  4  从数据库查询用户名和密码

###  5  配置加密方法类

###  6   form表单提交不成功的原因

###  7   JPA操作数据库
JPA操作数据库需要先引入jpa的依赖，可以在建工程时直接引入，也可以在pom.xml中手动引入

		<dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
		<dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <scope>runtime</scope>
        </dependency>

然后新建一个类，用来和数据库的表进行映射,加注解@Entity


    @Entity
    @Data
    public class userinfo {
	    @Id
	    @GeneratedValue
	    private long id;
	    String name;
	    String password;    
    }


然后新建一个接口类，继承JpaRepository<userinfo,Long> ，其中有两个参数，第一个写这个接口类对应的数据类，就是刚才我们建的表类型，第二个参数就是主键类型，然后借助IDE自动生成一些接口

    public interface userReposery  extends JpaRepository<userinfo,Long> {    
		//声明get函数
    	userinfo getByName(String name);  
  		//声明sava函数
	    @Override
	    <S extends userinfo> S save(S s);
    }

接下来写controller函数接口

	@Autowired
    userReposery ur;
 	//查询
    @GetMapping("/user")
    public String user(){
        userinfo myuser=ur.getByName("admin");
        return myuser.getName();
    }
	//写入
    @PostMapping("/user")
    public String adduser(@Validated userinfo u){
        /*userinfo a=new userinfo();
        a.setName("admin");
        a.setPassword("pss");*/
        ur.save(u);
        return "ok";
    }
POSTMAN写测试接口
![](JPApost.jpg)


###  7   JPA方言问题
上面的例子是在建工程时就引入了JPA，所以没有出现方言问题
后来我在以前的项目中试图引入JPA，然后按上面的步骤做了一遍，发现并不能自动生成表，然后查找问题发现和两个地方的配置有关

  JPA的配置在配置文件中需要加入下面几个配置，spring.jpa.hibernate.ddl-auto.update=true这个属性是自动建表的
然后发现自动建表失败，报错为：
> Error executing DDL via JDBC Statement

然后发现JPA涉及到数据库的方言问题spring.jpa.database-platform=org.hibernate.dialect.MySQL5InnoDBDialect
这个就是JPA的方言。

	spring:
  		jpa:
		    database-platform: org.hibernate.dialect.MySQL5InnoDBDialect
		    show-sql: true
		    hibernate:
		      ddl-auto: update 	
  		#数据库设置
  		datasource:
		    username: root
		    password: root
		    driverClassName: com.mysql.cj.jdbc.Driver
		    url: jdbc:mysql://127.0.0.1:3306/testmysecurity?setUnicode=true&characterEncoding=utf8&serverTimezone=UTC

mysql更改引擎(InnoDB,MyISAM)的方法_Mysql_脚本之家
[ https://www.jb51.net/article/57132.htm](https://www.jb51.net/article/57132.htm) 

该连接中提到mysql默认的数据库引擎是MyISAM，不支持事务和外键，也可使用支持事务和外键的InnoDB。

实际我通过HeidiSQL尝试，mysql5.7 默认使用的是 InnoDB， 查看MySQL配置文件my.ini配置也可以看到default-storage-engine=INNODB。

Springboot2.0中Hibernate默认创建的mysql表为myisam引擎问题 - tianyaleixiaowu的专栏 - CSDN博客
[https://blog.csdn.net/tianyaleixiaowu/article/details/79468277](https://blog.csdn.net/tianyaleixiaowu/article/details/79468277)

我使用SpringBoot2中的Hibernate，配置文件application.properties文件中配置的是spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQL5Dialect，效果是Hibernate使用的是MyISAM（通过HeidiSQL查看）。如果通过HeidiSQL手动建表，默认是InnoDB（查看MySQL配置文件my.ini配置也可以看到default-storage-engine=INNODB）。所以这里实际有个矛盾，就是MySQL5.7默认使用的引擎是InnoDB，而SpringBoot2.0中的Hibernate默认使用的是MyISAM。结合MySQL8已经放弃了MyISAM，另外MyISAM是非事务安全的，不支持外键，我选择修改Hibernate方言配置为InnoDB。

综上，如果想要采用InnoDB，就需要MySQL和Hibernate都做InnoDB相关的配置，由于MySQL5.7默认是InnoDB，所以只需要修改application.properties文件中的方言配置如下就行：

spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQL5InnoDBDialect


###  8   springboot的配置文件无法读取的问题

配置文件的路径设置错误  
在pom.xml中可以设置配置文件的路径，配置正确即可

		<resources>
			<resource>
				<directory>src/main/resources</directory>
				<includes>
					<include>**/*.properties</include>
					<include>**/*.xml</include>
				</includes>
				<filtering>false</filtering>
			</resource>
		</resources>