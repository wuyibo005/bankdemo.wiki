### Welcome to the bankdemo wiki
Jenkins构建docker注意事项
# 1、用Jenkins 构建多个module 的镜像时shell脚本需如下写：
docker build -t ccr.ccs.tencentyun.com/moto/eurekaservice:${BUILD_NUMBER} .
# 2、用Jenkins 构建单个module 的镜像时shell脚本需如下写：
docker login --username=100007533986 --password=******** ccr.ccs.tencentyun.com 
docker build  -f ./eurekaService/Dockerfile -t ccr.ccs.tencentyun.com/moto/eurekaservice:${BUILD_NUMBER} .
docker push ccr.ccs.tencentyun.com/moto/eurekaservice:${BUILD_NUMBER} 
即指定某个module 下面的dockerfile进行docker 镜像的build