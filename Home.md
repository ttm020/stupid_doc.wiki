# -- mariadb
 -- docker pull mariadb:10.4.16
-- docker run -d --name mariadb10.4 -p 3308:3306 -v D:/config/docker/mariadb/data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=123456 14b488eb2d72
docker run -d --name mariadb10.6 -p 3308:3306 -v D:/config/docker/mariadb/data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=123456 1431f5976afc  

# -- mysql
docker run -d --name mysql8 -p 3306:3306 -v D:/config/docker/mysql/data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=123456 4073e6a6f542

# -- redis
-- docker run --name redis5 -d -p 6379:6379 -v D:/config/docker/redis/data:/data 99ee9af2b6b1 --requirepass '123456'
docker run --name redis6 -d -p 6379:6379 -v D:/config/docker/redis/data:/data 028a4debc996 --requirepass '123456'


# -- camunda pull
docker pull camunda/camunda-bpm-platform:7.22.0
docker run -d --name camunda -p 8888:8080 camunda/camunda-bpm-platform:7.22.0

docker run -d --name camunda722 -p 8888:8080 -e DB_DRIVER=com.mysql.cj.jdbc.Driver -e DB_URL=jdbc:mysql://172.18.11.123:3306/camunda-demo?useUnicode=true&characterEncoding=UTF-8&serverTimezone=GMT%2B8&useSSL=false -e DB_USERNAME=root -e DB_PASSWORD=123456 camunda/camunda-bpm-platform:7.22.0
