# PickPeach

PickPeach 是一个基于 Android 原生开发的摘桃子小游戏示例项目。应用包含首页和桃园页面，用户可以进入桃园点击桃子进行采摘，退出桃园后会把本次采摘数量回传并累加显示在首页。

## 功能特点

- 首页展示猴子、桃子图标和累计摘桃数量。
- 点击“去桃园”进入桃园页面。
- 桃园页面提供 6 个可采摘桃子按钮。
- 点击桃子后桃子隐藏，并通过 Toast 提示当前采摘数量。
- 点击“退出桃园”或返回键时，将本次采摘数量回传到首页并更新总数。

## 截图

| 首页 | 桃园 | 采摘结果 |
| --- | --- | --- |
| ![首页](ScreenShot_2026-06-28_214148_617.png) | ![桃园](ScreenShot_2026-06-28_214200_291.png) | ![采摘结果](ScreenShot_2026-06-28_214211_415.png) |

## 技术栈

- 开发语言：Java
- 构建工具：Gradle
- Android Gradle Plugin：7.4.2
- Compile SDK：33
- Min SDK：21
- Target SDK：33
- 主要依赖：AndroidX AppCompat、Material Components、ConstraintLayout

## 项目结构

```text
PickPeach/
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/cn/itcast/pickpeach/
│       │   ├── MainActivity.java
│       │   └── PeachActivity.java
│       └── res/
│           ├── drawable-hdpi/
│           ├── layout/
│           │   ├── activity_main.xml
│           │   └── activity_peach.xml
│           └── values/
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
└── README.md
```

## 核心实现

- `MainActivity.java`：负责首页初始化、启动桃园页面，并通过 `ActivityResultLauncher` 接收桃园页面回传的摘桃数量。
- `PeachActivity.java`：负责桃园页面交互，点击桃子后隐藏对应按钮并累加数量，退出时通过 `Intent` 回传数据。
- `activity_main.xml`：定义首页布局，包括标题栏、背景图、猴子图片、摘桃按钮和数量文本。
- `activity_peach.xml`：定义桃园布局，包括桃树背景、6 个桃子按钮和退出按钮。

## 运行方式

### Android Studio

1. 使用 Android Studio 打开项目根目录。
2. 等待 Gradle 同步完成。
3. 选择模拟器或真机设备。
4. 点击 Run 运行 `app` 模块。

### 命令行构建

Windows:

```powershell
.\gradlew.bat assembleDebug
```

macOS/Linux:

```bash
./gradlew assembleDebug
```

构建完成后，调试包通常位于：

```text
app/build/outputs/apk/debug/app-debug.apk
```

## 注意事项

- `local.properties` 包含本机 Android SDK 路径，不应提交到 Git 仓库。
- 本项目适合作为 Android Activity 跳转、数据回传和基础 UI 交互练习示例。

## License

本项目未附带正式开源许可证，仅用于学习和演示。
