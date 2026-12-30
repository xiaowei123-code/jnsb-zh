# jinsb

iOS 27.0 - 27.2.1.

<img src="docs/duo_home.jpg" width="320" alt="iPhone Duo home screen with Atria, NetHUD and 2nd">

![status cluster on the iPhone Duo](docs/duo_cluster.png)

![MilkyWay on the iPad](docs/milkyway_ipad.jpg)

![NetHUD on the iPad](docs/nethud_ipad_zoom.png)

## Tweaks included

| tweak | what it does |
|---|---|
| NetHUD | upload and download speed in the status bar |
| 2nd | date under the status bar clock |
| MilkyWay | apps in floating windows, opened by a long press in the app switcher |
| Atria | home screen layout; off by default |
| Dock5 | five icons in the iPhone Duo's dock |
| DuoMirror | the iPhone Duo for the left hand: dock on the left edge, and Reachability |
| Cylinder | page effects on the home screen |

## Tweaks in the built-in source

| tweak | what it does |
|---|---|
| ClearDock | removes the glass behind the dock |
| LabelFade | fades or hides the names under the icons |
| NoPageDots | hides the page dots |

A source of your own: `source_template/`.

## Build

    TEAM=<team id> BID=<bundle id> ./build.sh

## Licence

terminus is GPL-3.0. Its third-party parts and the tweak sources keep their own licences. `jinsb/Cylinder` is from [ios-cylinder](https://github.com/vishalvinjapuri/ios-cylinder) (AGPL-3.0), with Lua (MIT) and the effect scripts of Cylinder and Cylinder Reborn (MIT); the licence texts are in that folder.

## 中文说明（汉化版）

这是 jinsb 的简体中文汉化版，支持 iOS 27.0–27.2.1。界面文字已翻译为中文，插件名（NetHUD、MilkyWay、Atria、Cylinder、Dock5、DuoMirror、2nd）保留英文。

使用方法：
1. 在「插件」标签页打开想要的插件开关；
2. 回到「日志」页，点右上角「注入」；
3. 插件未生效时点「注销桌面」刷新桌面；
4. 「插件源」标签页可添加第三方插件源（请只添加信任的源），内置源包含 ClearDock、LabelFade、NoPageDots。

注意：重启手机后需要重新注入；注入过程中可能重启，属利用不稳定，勿反复尝试。本汉化版未经构建验证，需要在 Mac 上用 Xcode 编译（填自己的 Team ID 与 Bundle ID），或等待作者发布成品包。
