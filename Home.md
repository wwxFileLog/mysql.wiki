
// 下载操作
// header("content-type:image/png");
// header("content-disposition:attachment;filename=a.txt");
// header("content-length:30KB");
// readfile("a.txt");

// mysql操作
// select * from tb1;  查询
// insert into tb1(name) value("zhangsn"); 插入
// delete from tb1 where id =1 删除
// update tb1 set name='haha' where id=2 更新

// 表索引
// net stop mysql
// net star mysql

// mysql -uroot  -proot --tee=‘d:\mysql_test.log’  保存路径


// drop db2; 删除表


// 创建表
// create table if not exists tb1

// 查看表的字段
// desc tb1

// 修改表名
// rename table tb1 to tb2  
// drop table tb1

// 数据的设计
// int float char varchar text longtext
// 日期
// date time datetime year timestamp
// int(11)  最大长度  



// mysql字符集
// 查看字符集
// show create database db1;

// 客户端和连接字符集
// default-character=utf8  

// 服务器，数据库和表的字符集
// character-set-server=utf8

// 校验字符集  做排序 按字符 或者按数字排序
// collation-server=utf8-deneral-ci


// 数据索引  
// 主键索引

// 普通索引  数据类型为text 不可以添加索引， 尽量使用id主见索引
	// index in_name(name)   

// desc  tb1   
// 查看索引MUL 表示普通索引


// 查看表的结果 
// desc select * from tb1\G    结尾部要加分号


// 查询普通索引和主键索引
// show index form tb2

// 查看帮助  ?   ?select 

// 添加普通索引和删除普通索引

// alter table tb1 add index in_name(name);
// alter table tb1 drop index in_name;


//添加 修改  删除字段
// alter table tb1 add  age int 
// alter table tb1 add  age int after id  在id之后添加
// alter table tb1 modify  age int not null default 10
// alter table tb1 drop age

// 修改列名
// alter table tb1 change age age2 int    存储类型也需要对应  索引会保留


// DDL  数据定义语言 create drop alter
// DML  数据操作语言 INSERT UPDATE DELETE
// DQL  数据查询语言 SELECT
// DCL  数据控制语言  grant commit  rollback


// 登陆直接使用数据库  mysql -uroot -paroot test


// 查看服务器的基本信息 \s

// Server characterset:    gbk  
// Db     characterset:    gbk
// Client characterset:    gbk
// Conn.  characterset:    gbk
// TCP port:               3306

// 表引擎默认MyIsam  速度快



// where使用

// delete from tb1 where id>3 and id<5
// delete from tb1 where id between d and 5
// delete from tb1 where id in(3,5,6)


// 别名可以使用空格代替
// select name as xingming
// select name xingming

// 去除重复
// select distinct id from tb1;

// 查询能空null
// select  id from tb1 where name is null;
// select  id from tb1 where name is  not null;

// 模糊查询 like
// select * from tb1 where name like '%4%'; 
// select * from tb1 where name like '%4%' or name like '%5%'; 

// 正则查询  部意见使用 mysql本身慢  正则会影响
// select * from tb1 where name regexp '^d';   例子以d开头


// order by 排序
// select * from tb1 order by name desc 降序
// select * from tb1 order by name asc升序  默认

// limit限制查询
// select * from tb1 order by name asc  limit 3  默认三个 
// select * from tb1 order by name asc  limit 0,3  


// mysql常用函数


// select  "aaaa"  直接输出
// select  "aaaa" as demo


// select concat("a","b");  连接字符串  等用于php "a"."b"

// rand  随机排序
// select * from tb1 order by rand()  
// select * from tb1 order by rand()  limit 3  使用函数 索引会失效

// count  函数
// sum  avg max min
// select max(id) min(id) from tb1;


// 分组聚合
// select name count(id) from tb1 group by name  分组需要配合聚合才有意义
// select name count(id) as testfrom tb1 group by name  order by test desc 分组要写在排序的前面

// having 条件使用 使用分组group by 不可以使用where
// select name count(id) as testfrom tb1 group by name  having test>=5  

// 多表查询

// 普通多表查询

// select user ,title,content from tb1,tb2 where tb1.id=tb2.id

// 多表分组聚合
// select user ,title,content ,count(tb1.name) from tb1,tb2 where tb1.id=tb2.id group by tb1.name


// 左连接
// select tb1.user tb2.title from tb1 left join tb2 on tb1.id=tb2.id

// 右连接 right

// 嵌套查询  数据优化会有问题  id索引会失效
// select user from tb1 where id in (select id from tb2);