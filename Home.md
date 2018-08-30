Welcome to the python-user-question wiki!
Pycharm中安装package出现microsoft visual c++ 14.0 is required问题解决办法

在利用pycharm安装scrapy包是遇到了挺多的问题。在折腾了差不多折腾了两个小时之后总算是安装好了。期间各种谷歌和百度，发现所有的教程都是利用命令行窗口安装的。发现安装scrapy需要的包真是多的要死啊。没有专门针对pycharm安装的。因此这里将自己的安装经验分享一下，希望能帮助一些pythoner少走一些弯路（废话到此为止，下面正题。。）

　　首先呢，你肯定要安装好了pycharm了，然后就是利用伟大的pycharm的自动查找安装第三方包，pycharm可以帮你找到大多数的第三方包，不需要你自己去网上查找和下载了。他会自动查找符合你添加python解释器的第三方模块。

       然后就要告诉你在哪里可以利用pycharm安装第三方的包了，首先打开pycharm的左上角的File然后找到setting的选项

打开了setting之后就像上图选定的蓝色的选项，然后就会出现已经安装好了的第三方的包。有没有发现图片的右侧有一个绿色的加号，点进那个加号，然后就会出现如下的窗口。

然后你想要什么包直接在搜索框中搜索就行啦，搜索到之后就会自动帮你选中，然后点击下面的intall Package就ok啦。安装成功了就会给你一个绿色的成功的提示的信息，如果安装失败了就会有一个红色的error的提示。如果安装失败了也不要着急，一般安装失败的原因是，你要安装的包还需要其他包的支持，因此你就去百度谷歌呗，看看还需要什么包，然后按照顺序一步步的来就行。

　　然后开始安装模块吧，既然要安装scrapy包，那你就要按照下面的顺序来安装了。


                                          scrapy

                    twisted包                         lxml包

       zope.interface包       pyopenssl包              liblxml包

顺序是由上到下。

安装twisted包的时候提示什么microsoft visual c++ 14.0 is required的错误。

百度和谷歌了很多地方，说要下个Microsoft Visual C++ 14.0包，发现CSDN有https://download.csdn.net/download/amoscn/10399046，可惜没有C币下不起。

后来发现可以通过Pycharm的terminal来自己安装。具体步骤如下

1、下载一个twisted包

   安装Twisted,进入http://www.lfd.uci.edu/~gohlk...下载对应twisted

   Twisted-18.4.0-cp36-cp36m-win32.whl我把它放在D:\Twisted-18.4.0-cp36-cp36m-win32.whl

  根据你的Python的版本选择合适的包，名称中间的cp36是python3.6的意思，amd64是python的位数

2、打开pycharm的view->Tool Windows->Terminal

在命令窗里输入pip install d:\Twisted-18.4.0-cp36-cp36m-win32.whl 安装Twisted包

3、安装Twisted成功后安装scrapy

     输入pip install scrapy

4、查看package
大功告成，以后所有的package都可以通过terminal来安装