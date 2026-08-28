# FaceAwayLock
Windows 人脸离开摄像头视野后自动锁屏软件
# FaceAwayLock

## 中文介绍

FaceAwayLock 是一款适用于 Windows 的人脸离开自动锁屏软件。当已检测到的人脸完全离开摄像头视野并超过设定时间后，软件会自动锁定电脑，适合办公室、实验室及其他需要离席保护的场景。

### 主要功能

- 人脸完全离开摄像头视野后自动锁定 Windows
- 支持选择电脑上的不同摄像头
- 自动适配摄像头常见分辨率
- 提供小型实时摄像头状态窗口
- 最小化后进入右下角系统托盘，不占用任务栏
- 可以设置是否随 Windows 登录自动启动
- 默认登录一分钟后启动检测，减少刚登录时误触发
- 通过远程桌面登录时不启动摄像头检测
- 摄像头画面仅在本机内存中处理，不保存、不上传

### 安装方法

1. 前往 [Releases](https://github.com/zanehit/FaceAwayLock/releases/latest) 页面。
2. 下载 `FaceAwayLock_Setup_v1.1.1.zip`。
3. 解压后双击 `FaceAwayLock_Setup_v1.1.1.exe`。
4. 按照安装向导完成安装。
5. 启动软件，选择摄像头并确认检测状态正常。

### 系统要求

- Windows 10/11 64 位
- 一台能够正常使用的摄像头

### 注意事项

- 首次使用前，请确认 Windows 摄像头权限已经开启。
- 建议先测试锁屏等待时间，确认符合自己的使用习惯。
- 当前安装包没有商业数字签名，Windows SmartScreen 可能显示“未知发布者”。
- 本仓库仅提供可以运行的安装文件，不包含源代码。

---

## English Introduction

FaceAwayLock is an automatic face-away locking application for Windows. When a detected face completely leaves the camera view for longer than the configured delay, the application automatically locks the computer. It is suitable for offices, laboratories, and other environments where unattended computer protection is needed.

### Key Features

- Automatically locks Windows when your face leaves the camera view
- Allows you to select from available cameras
- Automatically supports common camera resolutions
- Provides a compact live camera and detection-status window
- Minimizes to the system tray without occupying the taskbar
- Optional automatic startup when signing in to Windows
- Starts monitoring one minute after sign-in by default
- Does not start camera monitoring during Remote Desktop sessions
- Processes camera frames only in local memory
- Does not save or upload camera images

### Installation

1. Open the [Releases](https://github.com/zanehit/FaceAwayLock/releases/latest) page.
2. Download `FaceAwayLock_Setup_v1.1.1.zip`.
3. Extract the ZIP file and run `FaceAwayLock_Setup_v1.1.1.exe`.
4. Follow the installation wizard.
5. Start FaceAwayLock, select a camera, and confirm that detection is working correctly.

### System Requirements

- Windows 10/11 64-bit
- A working camera

### Notes

- Make sure Windows camera permission is enabled before first use.
- Test the lock delay before relying on the application.
- The installer is not commercially code-signed, so Windows SmartScreen may display an “Unknown publisher” warning.
- This repository distributes runnable installation files only. Source code is not included.
