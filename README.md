# Pitch²

**一杆开球，倾斜整座岛。**  ·  TYY  ·  muShenzhen Vibe Jam × CYTE

[下载 Windows 试玩版](https://github.com/tyy0045/Pitch2/releases/download/v1.0.0/Pitch2_Win64.zip)　·　[37 秒演示 MP4](https://github.com/tyy0045/Pitch2/releases/download/v1.0.0/Pitch2_Gameplay.mp4)　·　[UE 5.9 工程源码包](https://github.com/tyy0045/Pitch2/releases/download/v1.0.0/Pitch2_Coast_UE59_Source.zip)

![第二洞「潮汐弯岸」实机画面](media/TidalBend.jpg)

球从发球台飞起。越过最高点时，把右侧海岸压低一点，球会顺坡绕过沙坑。到了洞旗前，试着向反方向轻带一下鼠标，让球慢慢停在杯口。

Pitch 在高尔夫里是一记高抛短击，在三维空间里又代表俯仰。两次 Pitch，就成了 Pitch²。

## 开始游戏

在 Windows 64 位系统上完整解压 `Pitch2_Win64.zip`，双击根目录的 `PitchSquared.exe`。保留相邻的 Engine 和 PitchSquared 文件夹。无需安装 Unreal 编辑器。

|操作|按键|
|---|---|
|开始或选洞|Enter 开始，1–4 直接选洞|
|瞄准与发球|鼠标选落点，左键击球，右键回正，空格打默认球|
|控球|过最高点后，推鼠标或用 WASD 改变坡度，反向减速|
|查看球场|V 进入观景，滚轮调距离，再按 V 返回|
|重试与演示|R 重开本洞，F 观看或退出自动演示|
|菜单与语言|Esc 暂停或退出，M 返回主菜单，L 切换中英文|

## 四洞路线

|球场|过关提示|
|---|---|
|01 松风转角|空格开球，过最高点再按 D 降低右岸。|
|02 潮汐弯岸|顺着海崖转向，过两道浅色标记后轻点 S 减速。|
|03 雾谷分流|走外侧草地保留速度，或切过浅沙抄近路。|
|04 落潮石门|先抵消横风，保住冲上草脊的速度，越过潮沟再刹车。|

## 策划案字数

| 版本 | 工作表 | 汉字 | 非空白字符 |
|---|---:|---:|---:|
| 最初原稿 | 10 | 11,746 | 20,563 |
| 四洞版（含界面与交互） | 29 | 20,861 | 32,137 |

两版分别统计，四洞版比原稿增加 **9,115 个汉字**。[查看逐表明细和统计方法](docs/word-count.md)

## 工程与演示

下载 Release 里的 **Pitch2_Coast_UE59_Source.zip** 获取完整 UE 工程，解压后参阅包内 README。GitHub 自动生成的 Source code 归档只包含介绍、展示图片与字数统计。工程包含四洞地形与高度数据、UE C++、材质和 Blender 建模脚本。

四洞默认路线通过 Win64 自动试玩，第三、第四洞也已跑通近路。第一洞的四向倾斜和回正通过测试。演示中段为游戏内自动演示的连续录制，首尾已标注 Blender 渲染，配乐和效果声为后期合成。

## English

**One shot. An entire island to tilt.** Pitch² is a single-player golf puzzle game across four coastal holes. A pitch shot sends the ball into the air. Once it passes the apex, tilt the course itself to steer the ball around bunkers, brake near the cup and jump the final tidal gap.

Extract the Windows build and launch `PitchSquared.exe`. Press **L** for English, **Enter** to play or **F** to watch the demo. Aim with the mouse and click to shoot. Use **WASD** or the mouse after the apex. Press **Esc** to pause or quit.

The complete Unreal Engine 5.9 project is the **Pitch2_Coast_UE59_Source.zip** release asset.

---

TYY · Vibe Jam · Windows x64 · Unreal Engine 5.9 · Blender

TYY 负责玩法与美术方向、试玩反馈和取舍。AI 辅助关卡设计、代码、建模脚本、标题美术、测试与演示制作。