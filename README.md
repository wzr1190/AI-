# AI 视觉对话助手

一个基于 C++ 开发的 AI 视觉对话助手项目。

## 项目目标

本项目计划实现：

- 摄像头图像采集
- 图片 Base64 编码
- 多轮对话管理
- 视觉大模型 API 调用
- 命令行视觉问答交互

## 当前进度

当前版本完成了项目骨架初始化，并提供了一个最小可运行的 C++ 程序。

## 构建方式

```bash
cmake -B build -S .
cmake --build build
```

## 运行方式

Windows：

```bash
./build/ai_vision_chat.exe
```

部分 CMake 环境下，可执行文件位于：

```bash
./build/Debug/ai_vision_chat.exe
```

## 开发计划

- Step 1：初始化 C++ 项目骨架
- Step 2：添加配置读取模块 AppConfig
- Step 3：添加 Base64 编码模块
- Step 4：添加摄像头采集模块 Camera
- Step 5：添加 HTTP 请求模块 HttpClient
- Step 6：添加视觉模型客户端 VisionClient
- Step 7：添加多轮对话主程序

## Demo 视频

项目完成后将在此处补充 Demo 视频链接。
