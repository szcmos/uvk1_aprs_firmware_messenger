# uvk1_aprs_firmware_messenger

BG7ONE用爱发电，有任何问题请发邮件给“BG7ONE@QQ.COM”.//2026.12.18于深圳

在这个版本的基础上修改的衍生版本TechnikWeber https://github.com/TechnikWeber/uv-k1-k5v3-aprs-firmware/tree/messenger-v0.4.0-beta.2

今天好忙，先随便写写，欢迎测试。

UVK1的APRS模块_类似UVK10PRO的APRS发射功能

K1Tool.exe //刷机工具。

f4hwn.messenger.image.bin //固件镜像

cn_font.bin //汉字库

f4hwn.messenger.assets.bin //资源包

f4hwn.messenger.bin //可以用UV Studio 来刷，不过没必要，因为我提供了刷机工具。有上面三个就行，这个不用管。UV Studio   https://armel.github.io/uvstudio/#flash

K1接收到APRS.jpg //字面意思

刷机界面.jpg //字面意思

写频界面.jpg //字面意思

Quansheng_UV-K1_CN_ORG.csv //ANSI格式信道样板文件

Quansheng_UV-K1_EN_ORG.csv  //UTF-8格式信道样板文件

感谢armel https://github.com/armel/uv-k5-chirp-driver

感谢叮咚鸡 https://ethanyan6.github.io/Dondji/

尤其感谢TechnikWeber https://github.com/TechnikWeber/uv-k1-k5v3-aprs-firmware/tree/messenger-v0.4.0-beta.2

感谢github.com

具体要说的：

1.UVK1上真机测试通过，PTT UP / PTT DOWN/或者主动发射APRS包，发送APRS短信，存储APRS公开信息约220多条 短信约260条，超出覆盖旧信息。

2.支持中文信道名，支持ANSI或者UTF-8的CSV信道文件导入导出

3.支持外接9600的GPS标准模块，暂时未用模块测试，串口模拟发送通过。GPS模块需要给一个供电。

4.支持144.460 APRS通道或者跟随当前信道频率

5.支持K头刷机或者USB刷机。

6.内置收音机与VOX被删减，无法使用收音机包括APP收音机。因为芯片空间不够。

7.删除APP安装插槽，不能装其他APP，不解释

8.按键建议设置：//这样更符合使用逻辑。

F1Shrt	=	MONITOR 	//监听

F1Long	=	APRS ON/OFF	//APRS开关 主屏幕左上角“aprs”指示

F2Shrt	=	FLASH LIGHT	//LED开关

F2Long	=	MESSAGES 	//进入消息

M Long	=	MESSAGES 	//进入消息

9.APRS设置界面

Beacon now	//立刻发射一条APRS信号 测试用

Messenger=ON	//打开才能发射

Call=BGTEST	//您的呼号

SSID=1		//你的设备号，多个设备可以用不同的ID

Channel=none	//不改变

PublicBLN=ON	//不改变	

LobbyCQ=ON	//不改变

ISnet=none	//不改变

Beep=ALL	//是否开启侧音

Freq mode=MAIN	//MAIN跟随当前信道频率发射。Freq 根据下面的频率发射	

Freq=144.640	//辅助信道频率 上面设置MAIN则此参数无效

APRShold=100ms	//不改变

Voicehold=4S	//不改变

Encrypt=OFF	//加密 不开启

Key=none	//加密KEY 不开启

Path=WIDE1+2	//不改变

Beacon=OFF	//间隔发射时间，OFF则不用间隔，例如30S 则30S内多次按PTT也只发射一次。

TXmode=PTT UP	//建议PTT UP 松开PTT发射，即为APRS尾音

Status=Email:BGTEST@qq.com	//附加消息，写上你想播报的信息	

Position=FIXED	//FIXED 固定坐标 手动输入 //接了GPS模块选GPS	

Locator=---	//不改变

Lat=2200.00N	//北纬

Lon=11400.00E	//东经

Symbol=BIKE	//图标 随意设置

APRSaudio=ON	//侧音 发送是否有声音

Clear mailbox	//清除APRS收件箱

10.GPS新鲜度，5分钟没有获取到GPS坐标，则空心状态，空心状态可发APRS但是不带坐标。

11.自动从GPS获取日期与时间，GPS有信号的时候，日期时间是有效的

13.更新了一下K1Tool.exe //刷机工具 纠正了CSV与电台不对应的问题。//2026.12.19 BG7ONE

14.固件修改一下汉化部分，TX RX 保持英文

15.更新了中继APRS没有跟随的BUG 2026.12.24

好了先这样，先玩着吧。我要先忙了。BG7ONE 美好的祝福从深圳送给您 73！







