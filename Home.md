<a name="index"></a>
A visual exploration of Go GUI Options
======================================

This is a list of my personal explorations of some Go GUI libs and packages during 2018.

This list is biased towards feature-rich cross platform native GUI kits offering lots of widgets and features out of the box. There are a lot more webviews/html/js/css packages, but i didn't research them as they are not in my area of interest.

Conclusion: Not a single package is as feature rich and nice looking as Qt. But using Qt has severe licensing limitations when building closed-source commercial apps. If you don't mind an oldfashioned look you might want to use the Wx and GTK packages. Newer JS/CSS packages might provide more flexibility and modernism, but come with less widgets out of the box, and you really still need html/js/css skills most of the time. The platform native ui toolkit from Andlabs looks promising but only supports basic widgets, good enough for a lot of smaller apps. 

See also [awesome-go](https://github.com/avelino/awesome-go#gui) for a nicely maintained list of GUI packages.

### Index

* [OpenGL/SDL/Immediate Mode/GPU Based](#im)
* [HTML/Javascript/CSS/Electron Based](#js)
* [Qt Based](#qt)
* [Native Libraries](#native)
* [Other Platforms](#other)
* [Bonus: Terminal Based (TUI)](#tui)

<a name="im"></a>
# OpenGL/SDL/Immediate Mode/GPU Based

## [go-imgui](https://github.com/kdrag0n/go-imgui)

* Bindings package for [dear imGui](https://github.com/ocornut/imgui)
* Pros: [dear imGui](https://github.com/ocornut/imgui) itself is very complete and awesome.
* Cons: Couldn't get go-imgui to work, might be due to newer go versions.
* More Screenshots & Awesome Galleries: https://github.com/ocornut/imgui/issues/1607

![](https://cloud.githubusercontent.com/assets/8225057/20628927/33e14cac-b329-11e6-80f6-9524e93b048a.png)
![](https://raw.githubusercontent.com/wiki/ocornut/imgui/web/v160/editor_white.png)

## [nuklear](https://github.com/golang-ui/nuklear)

* Bindings package for [nuklear](https://github.com/vurtun/nuklear)
* Pros: Actively maintained, looks promising, easier to setup than go-imgui
* Cons: Newer and less features than imgui
* More Screenshots: https://github.com/vurtun/nuklear

![](https://cloud.githubusercontent.com/assets/8057201/13538240/acd96876-e249-11e5-9547-5ac0b19667a0.png)
![](https://cloud.githubusercontent.com/assets/8057201/13538243/b04acd4c-e249-11e5-8fd2-ad7744a5b446.png)
![](https://cloud.githubusercontent.com/assets/8057201/9976995/e81ac04a-5ef7-11e5-872b-acd54fbeee03.gif)

## [nanogui-go](https://github.com/gianpaolog/nanogui-go)

* This is a port of [nanogui](https://github.com/wjakob/nanogui)
* Pros: Looks nice
* Cons: This port doesn't seem that really maintained, but [nanogui](https://github.com/wjakob/nanogui) itself does.

![](https://github.com/wjakob/nanogui/raw/master/resources/screenshot.png)

## [eweygewey](https://github.com/tbogdala/eweygewey)

* Pros: Looks promising
* Cons: Not really actively developed.

![](https://raw.githubusercontent.com/tbogdala/eweygewey/master/examples/screenshots/basic_ss_0.jpg)

## [GXUI](https://github.com/nelsam/gxui)

* Pros: Someone actually willing to try to maintain and fork this
* Cons: Not really maintained, looks like crap.

![](http://s.chiparus.org/3/3700a3b095fdc249.png)

<a name="js"></a>
# HTML/Javascript/CSS/Electron Based

## [go-sciter](https://github.com/sciter-sdk/go-sciter)

* Bindings package for [sciter](https://sciter.com/)
* Pros: Actively developed, based on [sciter](https://sciter.com/) which has business customers.
* Cons: html/css based, might have a [commercial license](https://sciter.com/prices/)

![](https://camo.githubusercontent.com/19ca28916968c6e99f229ed8cd3ff188c34b505b/687474703a2f2f7363697465722e636f6d2f73637265656e73686f74732f736c6964652d6e6f72746f6e3336302e706e67)
![](https://camo.githubusercontent.com/734b574069da7fc4a7a7d6299811907d1b704048/687474703a2f2f7363697465722e636f6d2f73637265656e73686f74732f736c6964652d6e6f72746f6e2d6e69732e706e67)
![](https://camo.githubusercontent.com/535e708269b5ff8d34c3f6546e903b1347c8e120/687474703a2f2f7363697465722e636f6d2f73637265656e73686f74732f736c6964652d63617264696f2e706e67)

## [vecty](https://github.com/gopherjs/vecty)

* [Projects using Vecty](https://github.com/gopherjs/vecty/blob/master/doc/projects-using-vecty.md)
* [Example Vecty Project](https://github.com/gopherjs/vecty/tree/master/example)
* Pros: Actively maintained, React-like, clean interface, GopherJS
* Cons: You still need to tweak a lot ui/style-wise
* Screenshot is taken from [qlql](https://github.com/gernest/qlql)

![](https://github.com/gernest/qlql/raw/master/qlql.png)

## [Astilectron](https://github.com/asticode/go-astilectron/)

* Pros: Actively maintained, modern project, has packaging + bundling support.
* Cons: Javascript/CSS, comes without actual widgets for a GUI
* 2nd screenshot from [GroupMatcher](https://github.com/veecue/GroupMatcher) build using astilectron.

![](https://raw.githubusercontent.com/asticode/go-astilectron-demo/master/screenshot.png)
![](https://user-images.githubusercontent.com/21169289/27876279-cae46774-61b6-11e7-8f09-176ff8bbe598.PNG)

## [app](https://github.com/murlokswarm/app)

* Platform: OSX/Web
* Pros: Active development
* Cons: No windows/linux support

![](https://github.com/murlokswarm/app/wiki/assets/hello.gif)

<a name="qt"></a>
# QT Based

## [therecipe/qt](https://github.com/therecipe/qt)

* License: LGPL
* Has Packaging & Bundling Support
* Pros: Pretty much your only option for decent GUIs as of today
* Cons: License restrictions, no commercial license available, can be used for open-source projects only, see [FAQ](https://github.com/therecipe/qt/wiki/FAQ#licensing-1)
* Notes: See an example project using hot reloading of qml files at https://github.com/amlwwalker/got-qt
* 2nd screenshot from [Qt](https://doc.qt.io/qt-5/index.html) website.

![](http://s.chiparus.org/4/41aa0363769eca2a.png)
![](https://doc.qt.io/qt-5/images/dockwidgets-example.png)

## [go-qml](https://github.com/go-qml/qml)

* License: LGPL
* Cons: License restrictions, very outdated but a lot of new forks are available.
* Screenshot from old example by me https://github.com/tomarus/gohmap

![](https://camo.githubusercontent.com/546f2517d9bef13a6a8a4b3af7a48bc79d05762a/687474703a2f2f732e63686970617275732e6f72672f372f376435623535313465316261663534342e706e67)

## [qt.go](https://github.com/kitech/qt.go)

* Another Qt bindings package for Go.
* Cons: Also LGPL

<a name="native"></a>
# Native Libraries

## [andlabs ui](https://github.com/andlabs/ui)

* Platform: Native Windows/OSX, GTK on linux.
* Pros: Platform native, linux/win/osx.
* Cons: Mixed activity, small team, has only basic widgets but much potential.
* More Screenshots: https://github.com/andlabs/libui

![](https://github.com/andlabs/libui/raw/master/examples/controlgallery/darwin.png)
![](https://github.com/andlabs/libui/raw/master/examples/controlgallery/windows.png)

## [duit](https://github.com/mjl-/duit)

* Pros: Crossplatform
* Cons: Needs some dependencies

![](https://camo.githubusercontent.com/978c66373dd4717d8808047750d07e59f567af6c/68747470733a2f2f7777772e75656265722e6e65742f77686f2f6d6a6c2f66696c65732f647569742e706e67)

<a name="other"></a>
# Other Platforms

## [wxgo](https://github.com/dontpanic92/wxGo)

* Platform: wxWidgets
* License: Custom wxWindows license

![](https://github.com/dontpanic92/wxGo/raw/master/examples/screenshot.jpg)

## [walk](https://github.com/lxn/walk)

* Platform: Windows Only
* Examples: https://github.com/lxn/walk/tree/master/examples

![](https://camo.githubusercontent.com/ac1992d5d6bdaa0091b757fdaed23094c9c64b8f/687474703a2f2f692e696d6775722e636f6d2f6c5572674532512e706e67)

## [gotk3](https://github.com/gotk3/gotk3)

* Platform: GTK

![](https://a.fsdn.com/con/app/proj/gtk-mingw/screenshots/Glade-3.png)

<a name="tui"></a>
# Bonus: Terminal Based (TUI)

See [this blog post](https://appliedgo.net/tui/) for a better comparison of TUI's.

## [tview](https://github.com/rivo/tview)

* High level TUI implementation using [tcell](https://github.com/gdamore/tcell)
* Pros: All you need, has window management and text input support.
* Cons: No charts support.

![](https://github.com/rivo/tview/raw/master/tview.gif)

## [termui](https://github.com/gizak/termui)

* Pros: Has charts support.
* Cons: Lacks text input, not maintained, you need a fork to get it running.

![](https://github.com/gizak/termui/raw/master/_example/dashboard.gif)

## [gocui](https://github.com/jroimartin/gocui)

* [Projects using gocui](https://github.com/jroimartin/gocui#projects-using-gocui)

![](https://cloud.githubusercontent.com/assets/1223476/19418932/63645052-93ce-11e6-867c-da5e97e37237.png)

## [tui-go](https://github.com/marcusolsson/tui-go)

* Also based on [tcell](https://github.com/gdamore/tcell), Inspired by Qt

![](https://github.com/marcusolsson/tui-go/raw/master/example/chat/screenshot.png)
