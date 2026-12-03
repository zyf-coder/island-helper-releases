# 灵动助手 · Island Helper

给**魅族 22**（Flyme AIOS 2）用的灵动岛增强 App。在屏幕顶部绘制一个「药丸」胶囊，实时呈现正在播放的音乐信息。

界面参考 iOS Dynamic Island：纯黑胶囊、白色文字、Material 矢量图标。

---

## 为什么是自绘，而不是用系统实况通知

魅族官方把这个功能叫 **「实况通知」**（设置路径：系统设置 → 通知和状态栏 → 实况通知），媒体俗称灵动岛。

但 **Flyme 没有开放任何供第三方 App 往实况通知推送内容的公开 API / Intent**。逐篇核查魅族开放平台完整文档树后，ROM 适配类只有两篇：

| 文档 | 内容 | 能否用于实况通知 |
|---|---|---|
| [桌面图标角标](https://open.flyme.cn/docs?id=207) | ContentProvider `content://com.meizu.flyme.launcher.app_extras/badge_extras` | 否，只是角标 |
| [系统媒体控件 & 状态栏歌词](https://open.flyme.cn/docs?id=239) | 反射 `Notification.FLAG_ALWAYS_SHOW_TICKER` | 否，只是歌词 |

魅族推送 SDK（`com.meizu.flyme.push.*`）的公开字段里也只有通知栏下发能力，没有任何胶囊相关项。已接入的实况通知（百度地图、12306 等）全是厂商直连商务合作，第三方无自助通道。

所以本项目走**自绘路线**：用 `WindowManager` 的 `TYPE_APPLICATION_OVERLAY` 在状态栏区域画一个胶囊，视觉与交互对齐系统实况通知。

**这反而是优势**：不依赖厂商白名单、不受「逐 App 实况通知开关」限制，任何 Android 8+ 机型都能用。

---

## 音乐信息怎么来的

反向读取系统当前活跃的 `MediaSession`：

```kotlin
MediaSessionManager.getActiveSessions(notifListenerComponent)
```

网易云 / QQ音乐 / 酷狗 / Spotify / YouTube Music 全都遵守 MediaSession 协议，系统媒体控件就是这么来的。播放/暂停/上下曲通过 `MediaController.transportControls` 转发。

> 注意：`MediaButton` / `KeyEvent` 已废弃，必须走 `MediaSession.Callback`。读取他人会话需要用户授予「通知使用权」，未授权时系统直接拒绝返回。

App 内的 `NotifListener` 服务本身不解析任何通知，只承担一个必要的身份角色 —— `getActiveSessions()` 要求调用方传入一个已声明、且用户已授权的通知监听组件。

---

## v0.5.0 修复了什么

「屏幕顶部完全不显示胶囊」这个问题，v0.5.0 集中修了一批根因：

**线程问题（最关键）**

悬浮窗的 `addView` 和所有 View 刷新都必须在主线程，而 v0.4.x 是在后台轮询协程里直接调的。抛出的 `CalledFromWrongThreadException` 被 `runCatching` 静默吞掉，结果就是「服务在跑但屏幕空白」。现在 `show()` / `hide()` / 渲染回调全部收敛到主线程。

**窗口位置**

恢复并保留 `FLAG_LAYOUT_NO_LIMITS`，并加上 `layoutInDisplayCutoutMode = SHORT_EDGES`，让窗口能画进挖孔区；inset 用 `WindowInsetsCompat.CONSUMED` 消费掉（`WindowInsets.CONSUMED` 是 API 30 才有，minSdk 26 上会 `VerifyError`）。

**窗口存活判定**

原来 `isShowing` 只看 `container != null`。系统悄悄 `removeView` 后引用还在，看门狗永远不会重建窗口 —— 这正是「服务在跑但屏幕空」的漏网场景。现在改用 `isAttachedToWindow` 判断。

**可见性**

纯黑胶囊在 Flyme 的黑色状态栏上完全分辨不出来。现在加了一圈浅色描边。

**诊断能力**

`addView` 的异常原来被空 `catch` 吞掉，用户什么都看不到。现在设置页会直接显示失败原因（权限未开启 / 系统拒绝 / 其他），并显示「胶囊 已显示/未显示」。

**自愈**

- 服务被系统回收后，打开 App 会自动重新拉起
- 看门狗发现窗口被移除会自动重建（失败时退避，避免刷日志）
- `BootReceiver` 用 `goAsync()` 启动，规避 Android 12+ 的前台服务启动限制

**其他**

- `MediaController` 之前每秒无条件新建一个且从不释放，现在只在会话切换时重建
- `IslandState` 的 `cards` / `listeners` 之前是后台线程写、主线程读，现在加锁
- 展开态的进度条之前永远停在 0 —— 重绘签名里漏了 `positionMs`，已修
- Android 13+ 动态申请 `POST_NOTIFICATIONS`

---

## 界面

**收起态**（药丸）

```
┌──────────────────────────────────────┐
│  平凡之路                            │
└──────────────────────────────────────┘
```

**展开态**（点一下，缩放动画展开）

```
┌────────────────────────────────────────┐
│  ┌────┐  平凡之路                      │
│  │封面│  朴树 · 猎户星座                │
│  └────┘  ▬▬▬▬▬▬▬▬▬▬▬▬▬▬░░░░░          │
│           2:15 / 3:57                  │
│           ◀◀    ▶    ▶▶    ✕           │
└────────────────────────────────────────┘
```

收起态只显示歌名 —— 胶囊可用宽度有限（实测约 300px），塞下歌名加三个按钮会把歌名挤成半截字。播放控件在展开态。

### 液态玻璃视觉

胶囊背景用 `LiquidGlassDrawable` 绘制，仿 iOS 26 的 Liquid Glass：半透明玻璃底 + 顶部高光 + 左上角柔光 + 边缘折射描边（上边亮、下边暗，制造玻璃厚度感）。

没有用 `RenderEffect` 做真实背景模糊 —— 那需要跨窗口合成下层 App 内容，第三方 App 拿不到。纯黑胶囊在 Flyme 的黑色状态栏上完全分辨不出来，所以玻璃底用深灰冷调（`#1C1C1E`）加高光描边。

### 弹簧动画

展开/收起用阻尼弹簧（`island/Spring.kt`），欠阻尼会过冲再回弹 —— iOS 灵动岛那种「先拉伸再回弹」的 Q 弹感。

| | 刚度 | 阻尼比 | 时长 | 过冲 |
|---|---|---|---|---|
| 展开 | 520 | 0.78 | 311ms | 2% |
| 收起 | 700 | 0.88 | 237ms | 0.3% |

自己实现而没用 `androidx.dynamicanimation`：那个库的 AAR 在本项目的 AGP 8.2.2 下解析不到编译 classpath，而自己算也就是一个衰减正弦函数，还少一个依赖。

圆角在展开时从胶囊圆（19dp）连续过渡到卡片圆角（28dp），动画期间同步调整窗口尺寸，避免出现「宽度瞬间跳变 + 缩放动画」的割裂感。

### 音乐灵动岛

收起态：左侧圆形封面 + 右侧音频律动波形（`WaveformView`，用播放位置做相位，随播放跳动、暂停静止）。

展开态：大卡片展示封面、歌名、歌手、进度条、上下曲/播放暂停按钮。点封面或歌名跳回音乐 App，点空白处收起。

### 位置对齐

胶囊的垂直位置锚在**挖孔的垂直中心**（减去自身高度的一半），水平位置锚在**挖孔的水平中心**（窗口 `x = 挖孔中心 - 窗口宽/2`，窗口 gravity 用 `TOP` 而不是 `CENTER_HORIZONTAL`，因为要自己算 x）。

没有挖孔时退回状态栏顶部对齐 —— 注意不能用「状态栏高的一半」当胶囊中心：胶囊有 38dp，比状态栏（约 28~32dp）还高，中心对齐会让胶囊顶到屏幕顶之外，反而压住挖孔。

展开卡片以胶囊底部为锚向下生长（38dp 顶部偏移），顶边紧贴胶囊底边，中间无缝隙。

### 点击外部收缩

展开态的窗口会变成**全屏**（全屏宽 × 全屏高），卡片下方铺一层透明触摸层（`outsideScrim`），点屏幕任意处即收起。

> 触摸层必须全屏宽。用卡片宽（320dp）的话，点屏幕左右两侧收不起来。

为什么不用独立的哨兵悬浮窗：后添加的窗口 z-order 更高，会盖在灵动岛卡片上面导致卡片点不到。做成同一个窗口里的下层 View 更可控。

收起动画一开始就把触摸层撤掉 —— 否则窗口缩回胶囊大小的过程中会挡住下层 App。

触摸层必须单独 `measureChild`：自绘 `onMeasure` 只测卡片的话，触摸层尺寸是 0×0，既铺不满也收不到触摸。

展开卡的缩放锚点设在顶部（`pivotY = 0`）—— 默认是 View 自己的中心，展开时卡片会从自己中间长出来，和胶囊之间裂开一条缝。

窗口尺寸必须等 View 首次 measure 之后才可靠：用 `addOnLayoutChangeListener` 拿实际尺寸，`post` 时 View 可能还没 measure，尺寸会是 0，跳过的话窗口就永远停在占位尺寸，顶部那片透明区会吞掉下层 App 的触摸。

### 音乐卡片

收起态：左圆形封面 + 右 3 根波形条，整体高度对齐状态栏图标。

展开态（iOS 三段式）：上排封面 + 歌名 + 歌手，中排独立进度条行（2dp 细，轨道 60% 白），下排上一曲/播放暂停/下一曲。

波形周期 800ms、频率 1~2 倍频、幅值收敛到 60% —— 之前 5 根高频跳动看起来很躁。

封面从 `METADATA_KEY_ALBUM_ART_URI` 下载（后台线程 + LruCache + 采样解码），很多播放器只给 URI 不给 bitmap。取不到时用音乐图标占位，不是空白黑块。

### 位置与外观自定义

设置页新增「灵动岛外观」分组，改动**立刻生效**，不用重启服务：

| 项 | 范围 | 说明 |
|---|---|---|
| 垂直位置 | -60 ~ 60 dp | 相对自动位置上下微调（正数下移） |
| 水平位置 | -60 ~ 60 dp | 相对自动位置左右微调（正数右移） |
| 对齐方式 | 挖孔 / 屏幕居中 | 横向对齐到哪里 |
| 胶囊高度 | 28 ~ 52 dp | 收起态高度 |
| 圆角 | 0 ~ 30 dp | 0 = 全圆（胶囊形） |
| 文字大小 | 11 ~ 20 sp | 收起态歌名字号 |
| 波形 / 封面 | 开关 | 收起态是否显示 |
| 动画风格 | 弹簧 / 平滑 / 快速 | 展开收起的动效 |
| 动画速度 | 50% ~ 200% | 时长倍率 |

还有「恢复默认外观」一键还原。

位置这类东西各机型差异太大（状态栏高度、挖孔位置都不同），
自动算出来的位置不一定合手 —— 有了手动微调就不用等 App 改版。

### 动画

展开用阻尼弹簧（欠阻尼会过冲再回弹，iOS 灵动岛那种 Q 弹感）：

| | 刚度 | 阻尼比 | 时长 | 过冲 |
|---|---|---|---|---|
| 展开 | 520 | 0.78 | 311ms | 2% |
| 收起 | 700 | 0.88 | 237ms | 0.3% |

**收缩是两段式**：先淡出内容（约占前 35%），再收缩尺寸。
内容和尺寸同时收缩的话，内容会在缩小过程中溢出卡片边界。

动画锚点设在卡片顶部（`pivotY = 0`）—— 默认是 View 自己的中心，
那样卡片会从自己中间长出来，和胶囊之间裂开一条缝。

自己实现（`island/Spring.kt`）而没用 `androidx.dynamicanimation`：
那个库的 AAR 在本项目的 AGP 8.2.2 下解析不到编译 classpath，
自己算也就是一个衰减正弦函数，还少一个依赖。

### 导航

数据来自导航 App 写到通知栏的那条通知，由 `NaviSource` 解析。

**识别分两轮**：

- 第一轮按包名白名单（高德/百度/腾讯/Google Maps），判定可以宽松
- 第二轮兜底扫其它通知 —— 高德有些版本/分身/服务进程的包名不是 `com.autonavi.minimap`，按包名筛会全漏

第二轮必须严格：包名要含导航 App 特征（`minimap`/`baidumap`/`amap`…）**且**命中特征词。`ongoing` 单独作为判据在全局范围太危险 —— 网易云、微信、下载器都有常驻通知，会把别的 App 误判成导航。

**公交导航降级**：公交/地铁/步行/骑行的持续通知没有转向和距离字段，只有「持续为您提供公交语音导航服务」这类文案。识别到就显示公交图标 + 「公交导航中」，展开卡片副标题显示通知原文全文，并提供「打开导航」按钮 —— 绝不显示空白或「无」。

驾车导航仍按正则提取转向（`左转`/`右转`/`直行`…）、距离（`300米`/`1.2公里`）、下一站。

**文本来源有三条**（`NaviSource.extractTexts`）：

1. **extras 全部键值** —— 公开 API，最快，多数通知走这条就够
2. **RemoteViews** —— 新版高德把导航内容渲染在自定义布局里，`extras` 只有空壳，
   必须反射 `RemoteViews` 的内部 action 才能拿到真正的文本（`RemoteViewsTextExtractor`）
3. **tickerText** —— 系统滚动文本

判定「是否在导航」依据的是**导航通知现在还在不在**，而不是「通知多久没更新」。后者在地铁、隧道、堵车时（高德可能 1-2 分钟不更新通知）会把「还在导航」误判成「导航结束」。通知是本地的，没信号也照样读得到。

设置页显示「导航通知摘要」，解析失败时能直接看出是**没收到通知**（权限/服务问题）还是**收到了但文本读不出来**（解析问题）。

### 多源仲裁

`IslandState` 持有各来源的卡片，按优先级排序（导航 30 > 音乐 10）。展开态左右滑动可以切到其它活跃来源，用户的选择不会被下一秒的轮询抢回去。

音乐暂停超过 5 分钟会自动降级，让位给导航等更重要的信息。

### 悬浮窗尺寸

窗口用**固定尺寸**而不是 `WRAP_CONTENT` —— 展开动画期间尺寸要连续变化，`WRAP_CONTENT` 改不动。尺寸跟着内容走，所以收起态窗口就只有胶囊那么大，多余的透明区域不存在，不会拦截下层 App 的触摸。

几个容易踩的坑：

- **收起态标题不能用 `weight`**。父 spec 是 `AT_MOST`（窗口宽度上限），`LinearLayout` 会把剩余空间全分给带 weight 的子项，胶囊会被撑成整屏宽的黑条
- **窗口高度要算上 margin**。`measuredHeight` 不含 `topMargin`，展开卡片有 38dp 顶部偏移（从胶囊底部往下长），漏算就会把卡片底部裁掉
- **刚置 `VISIBLE` 时不能直接读 `measuredWidth`**。测量要等下一帧 traversal，此时读到的还是旧值（可能是 0），会让动画把窗口插值到 0×0
- **动画期间不要每帧 `updateViewLayout`**。那会触发整个窗口重新测量布局，60fps 下有明显的性能开销，这里节流到 30fps

---

## 安装

### 下载

源码仓库是私有的，Release 资产需要登录才能下载。公开下载请用下面任一地址（均为公开访问，无需登录）：

**v0.13.0（最新版，推荐）**

```
https://github.com/zyf-coder/island-helper-releases/releases/download/v0.13.0/island-helper-v0.13.0.apk
```

**其他 CDN 镜像**（Release 页地址在部分网络下可能打不开时备用）

```
https://testingcf.jsdelivr.net/gh/zyf-coder/island-helper-releases@main/island-helper-v0.13.0.apk
https://cdn.jsdelivr.net/gh/zyf-coder/island-helper-releases@main/island-helper-v0.13.0.apk
https://raw.githubusercontent.com/zyf-coder/island-helper-releases/main/island-helper-v0.13.0.apk
```

APK 为 debug 签名，包名 `com.mimo.island.debug`，约 2.1 MB，可直接覆盖安装旧版本。

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### 使用

打开 App，按提示授予三项权限：

1. **悬浮窗** —— `Settings.canDrawOverlays()`，用来画胶囊
2. **通知使用权** —— 读取 MediaSession（音乐）
3. **忽略电池优化** —— 避免后台被杀掉

然后打开「启动灵动岛服务」。退到桌面，屏幕顶部会出现胶囊。

> 「通知使用权」是必须的：Android 11+ 读其他 App 的 MediaSession 强制要求这个权限，没开就读不到音乐，胶囊会一直显示「待命」。

---

## 项目结构

```
app/src/main/java/com/mimo/island/
├── MainActivity.kt              权限引导 + 运行开关（iOS 风格设置页）
├── island/
│   ├── IslandCard.kt            统一卡片模型
│   ├── IslandState.kt           状态总线 + 重绘签名
│   └── IslandView.kt            胶囊与展开面板（纯代码构建）
├── service/
│   ├── IslandService.kt         前台服务，驱动音乐轮询
│   ├── FloatWindowController.kt WindowManager 悬浮窗
│   ├── NotifListener.kt         通知监听（仅作为 getActiveSessions 的调用方身份）
│   └── BootReceiver.kt          开机自启 + 偏好存储
└── source/
    ├── MediaSource.kt           音乐：MediaSession 读取与控制
    └── Models.kt                数据结构
```

`app/src/debug/` 下有一个仅 debug 构建存在的 `FakeMediaService`，用于自动化测试时伪造 MediaSession。

## 构建环境

- JDK 17
- Android SDK：platform 34、build-tools 34.0.0
- Gradle 8.14.3（wrapper 已附带）
- minSdk 26 / targetSdk 34

---

## 已知限制

- 部分音乐 App 不发布完整 MediaSession，显示为「待命」，控制按钮不可用
- 悬浮窗在部分 ROM 需要电池优化白名单才能后台保活
- Flyme 的「后台弹出悬浮窗」是独立于「显示悬浮窗」的开关，需在系统设置里手动开启，否则退到后台后悬浮窗会被回收
- 这是自绘悬浮层，**不写入 Flyme 系统的「实况通知」列表**，锁屏时也不会像系统实况通知那样转成横幅
- 展开面板的封面依赖音乐 App 在 MediaMetadata 里提供 album art，部分 App 不提供

## 版本更新

App 启动时会自动检查 GitHub Release 的最新版本，有新版就弹出更新说明（显示该版本的 Release notes），点「下载」直接打开 APK 下载页。

- 自动检查频率限制为**一天一次**，避免每次开 App 都联网
- 设置页「关于 → 检查更新」可以手动触发
- 版本号按语义化版本比较 —— `0.11.10` 会正确识别为比 `0.11.9` 新（字符串比较会搞错）

自己发版：改 `app/build.gradle.kts` 的 `versionCode` / `versionName` → 打 tag → GitHub Actions 自动出 Release。

---

## 单元测试

没有设备也能验证 View 不会崩 —— 用 Robolectric 在 JVM 上跑真实 Android 框架代码：

```bash
./gradlew :app:testDebugUnitTest
```

`IslandViewSmokeTest` 覆盖构造、测量、布局，以及展开/收起、切换内容源的反复切换。

这个测试是有来由的：v0.11.0 「打开就闪退」的根因是同一个 View 被加到两个父容器
（`IllegalStateException: The specified child already has a parent`），
肉眼和 lint 都查不出来，是靠这个测试定位的。

## 许可

MIT
