# Ubuntu18.04 OpenCV4.1.1

## 安装依赖
<br>
$ sudo apt-get install cmake #如果已经安装过cmake，则该步骤省略
$ sudo apt-get install build-essential libgtk2.0-dev libavcodec-dev libavformat-dev libjpeg-dev libswscale-dev libtiff5-dev


## 下载源文件
1：下载 openCV (from https://github.com/opencv/opencv/releases)
2：下载同以版本的opencv_contrib exra modules from OpenCV. (from https://github.com/opencv/opencv_contrib/releases)
3：解压openCv,把opencv_contrib解压拷贝到openCv目录
## 安装过程
1 进入解压后的文件夹
`cd opencv-4.1.1/`
2 创建一个编译文件夹build，并进入。
`mkdir build`
`cd build/`
3 cmake
网上教材没有把-D后面空格去掉，碰上Make error the source directory does not exist问题
`
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local/ -DWITH_TBB=ON -DBUILD_NEW_PYTHON_SUPPORT=ON -DWITH_V4L=ON -DWITH_QT=OFF -DWITH_OPENGL=ON -DOPENCV_EXTRA_MODULES_PATH=~/opencv/opencv-4.1.1/opencv_contrib-4.1.1/modules/ ~/opencv/opencv-4.1.1
`
4 生成可执行文件安装
`make -j4`
`sudo make install`
5 设置opencv位置
`sudo /bin/bash -c 'echo "/usr/local/lib" > /etc/ld.so.conf.d/opencv.conf'`
`sudo ldconfig`
`sudo apt-get update`
## 测试
在python命令行中输入
`import cv2`




