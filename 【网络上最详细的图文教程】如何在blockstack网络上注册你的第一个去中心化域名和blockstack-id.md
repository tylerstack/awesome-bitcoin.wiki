如何在 blockstack网络上注册你的第一个去中心化域名和blockstack id


blockstack id 类似于qq登录或者微信一键登录，在github上高达6k的点赞，已经有数千的程序员使用这个blockstack架构来开发dapp。使用blockstack id 对于普通用户和开发者有2个作用：

1. 可以不用注册app，直接登录。体验众多的dapp。比如类似于百度网盘的xordrive
2. 开发者可以免去写注册、登录的代码，省去大量开发时间，api比google outh或者qq一键登录更加友好、简单。

首先我们点击打开他们的官方网站 https://www.yournewinternet.com/?grsf=ssoby4 

然后会出现很多提示：你可以通过这个网站注册blockstack id 并获得大约1美金左右的免费比特币。不过经过我测试，中国的手机号是不行的，但是可以得到一个免费的blockstack id。ok，我们继续.当看下面的图片时，我们直接点击紫色的next按钮。

![image](https://i.ibb.co/0y3xsQF/2019-12-21-6-30-34.png)
![image](https://i.ibb.co/2Yfm6D9/2019-12-21-6-30-43.png)
![image](https://i.ibb.co/mNTjpT0/2019-12-21-6-30-50.png)
![image](https://i.ibb.co/MVKZTX2/2019-12-21-6-30-56.png)
![image](https://i.ibb.co/X3JGMZy/2019-12-21-6-31-55.png)

最重要的环节来了，当你填写的手机号验证通过后，我们就到了https://browser.blockstack.org/ 这个页面来注册一个blockstack id，我用的是Estonia的号码，大家也可以尝试别的国家试试。

接下来就非常简单了，点击紫色create new id按钮，如图所示：

![image](https://i.ibb.co/Syjx9H6/1.png)

填写一个用户名，程序会自动检测是否已经被注册过。

![image](https://i.ibb.co/nBSrzn9/1.png)


然后我们在输入一个邮箱地址，用来保存我们的recovery key

![image](https://i.ibb.co/Vq8yKpQ/1.png)

⚠️注意：这个密钥不能分享给任何人！！类似于比特币的私钥，这个recovery key也是在本地电脑生成的，如果你丢失，是无法找回这个密钥的！

ok，我们继续，点击紫色按钮secret recovery key 显示密钥明文，把我们的密钥保存到一个安全的地方。


![image](https://i.ibb.co/hs4vB1B/1.png)


ok，一旦你验证你的密钥后，网页会提示你注册成功。 你就可以到: https://browser.blockstack.org/ 这个页面去体验300个去中心化的网站和应用程序。

或者你也可以去 dapp.co  这个网站里面查看最新的基于blockstack架构开发的 dapp。

去这个网址下面查看你的比特币余额: https://browser.blockstack.org/wallet/receive  我用的是Estonia免费的号码注册，也没有收到。 估计薅羊毛的人太多，被官方屏蔽了。

这里说明：youname.id.blockstack 这样格式的blockstack id 是免费的。但是如果你想更近一步，注册一个去中心化的域名例如:alibaba.id 或者google.id 是需要费用的，那么跟godaddy上注册域名例如:xxx.com 或者mydonamin.org这种格式的有什么区别呢？ ok，目前这种去中心化域名还没有实现成功，目前主流的浏览器firefox、chrome都不支持这种格式。不过你可以去blockstack explorer上搜索alibaba.id或者58.com ，上面标注了具体注册的时间，和区块位置。简单地说，比特币的用户是不是每个人的电脑上都存储了一个账本呢？这个包含了每个人转账记录的账本是一致的。blockstack的用户，每个人的电脑上都存储了一个域名账本，这个域名账本包含了每个人注册、和转移域名的记录。如果你精力足够，可以看下面注册blockstack 去中心域名的教程。



1.从官方网站和 github 上下载最新版本的浏览器：

https://github.com/blockstack/blockstack-browser/releases

https://blockstack.org/install

2.点击桌面 icon，按照提示安装。

![image](https://i.imgur.com/jUJZPi0.png)

3,回到首页 http://localhost:8888/

![image](https://i.ibb.co/w641rNb/2018-02-08-9-56-42.png)

4.点击 IDS, 进入个人简介页面, 点击 ADD A USERNAME 按钮

![image](https://i.ibb.co/0BBy3CN/2018-02-08-9-59-05.png)

5.输入你想注册的域名，例如：myfirstblokchain.id , yumingmingcheng.id

![image](https://i.ibb.co/Rb2X8Zh/2018-02-08-10-00-42.png)



6.充值一定数量的 bitcoin 到 blockstack 钱包。充值成功后，去 https://explorer.blockstack.org/  查询注册的状态。大概需要24小时的同步时间。

![image](https://i.ibb.co/bsWHYGr/2018-02-08-10-16-29.png)

7.他们官网对去中心化的域名的问答： https://blockstack.org/faq

请注意：这个区块链网络只能注册最多2年期限的“域名”，2年后，你还要续费。所有用户电脑客户端的保存的域名记录数据库类似与 bitcoin 用户保存的总账本ledger数据库，每个用户电脑客户端都会存储所有已经注册的“域名”。




