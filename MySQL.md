http://software.dell.com/products/toad-for-mysql/

[Installing MySQL (Windows 7)](https://www.youtube.com/watch?v=O4xXzTIcnDE)

**Service Problem – service on local computer started and then stopped”:**

right click on “My Computer”
choose Manage
right click on Application log
choose Properties
change maximum log size to bigger value
check “Overwrite events when needed”

**Password Issue:**

This is a problem experienced by people who downloaded the recent version (i.e MySQL 5.7.10)
the problem is there is a temporary password for this version
after you typed in  bin>mysql -u root -p  ...

you have to type in the password which is different for every person who downloaded it.. 
for doing so go to ur Mysql directory in C (or wherever u extracted it to) , go to the file 'data'. There would be an ERR file with your computer's name on it.
Open that file using notepad 
in the 6th line of commands, there would be a line as follows

[Note] A temporary password is generated for root@localhost: '(your password)' 
copy that password and paste it in the command prompt

**Install as service:**

_Go to installation path_ and enter mysqld --install 
Start from services manager

Remove: mysqld --remove
Delete: sc delete MySQL

**Change root pwd:**
ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass';

**Login:**
mysql -u user -p

**Create user:**
create user 'user'@'localhost' identified by 'password';

**Grant adm privileges:**
grant all on dbname.* to 'user'@'localhost';

**Change user pwd:**
set password for 'user'@'localhost' = 'password';

**Create db:**
create database dbname default character set utf8 default collate utf8_general_ci;

**Change db:**
use dbname;