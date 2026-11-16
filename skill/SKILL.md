---
name: f5tts-repo
version: 1.0.0
description: 包装F5-TTS为一个服务
trigger_conditions:
  - 需要理解、修改或排障 f5tts 的代码
  - 在 f5tts 里定位入口、数据表、对外契约或构建方式
---

# f5tts 仓库技能

> 由仓库实际内容生成的骨架（README/目录/模型定义/契约/构建脚本逐项取证）。新增判断与坑位请直接在下面对应小节补充。

## 定位

**包装F5-TTS为一个服务**

英伟达驱动按照显卡类型到[英伟达网站](https://www.nvidia.com/en-us/drivers/details/241089/)下载后，执行 执行下列步骤 url：/api/addvoice 方法：POST 上传数据 speaker:播音员名称 ref_audio：声音文件 ref_text: 录音相应的文字 返回：添加成功返回UiMessage的json文件 出错则返回UiError的json文件 url:/api/inference 方法：POST 数据： prompt:正文文本 speaker：播音员名

- 远端：`https://github.com/yumoqing/f5tts.git`
- 默认分支：`main`（共 3 个提交）
- 最近提交：2026-11-03 `4671096` chore: 忽略构建/测试临时文件
- 规模：38 个文件；Shell 4，JSON 3，Python 2

## 目录结构

- `wwwroot/` — 前端页面与 `.dspy` 契约（服务端渲染入口）（16 个文件）
- `samples/` — 6 个文件
- `script/` — 脚本（4 个文件）
- `app/` — 应用级初始化 / 菜单与页面装配（2 个文件）
- `conf/` — 配置（`config.json`；密码为 AES 密文）（2 个文件）
- `logs/` — 1 个文件
- 根文件：`.gitignore`、`README.md`、`f5tts.service`、`install`、`requirements.txt`、`start.sh`、`stop.sh`

## 对外契约（`.dspy`，6 个）

- `wwwroot/`：3 个 — get_speakers.dspy、t.dspy、test1.dspy
- `wwwroot/v1/addvoice/`：1 个 — index.dspy
- `wwwroot/v1/infer_stream/`：1 个 — index.dspy
- `wwwroot/v1/inference/`：1 个 — index.dspy

## 构建与运行

- `requirements.txt`：10 项（numpy、soundfile、cached_path、redis、pycld2、cn2an）
- `start.sh`
- `stop.sh`

## README 要点与注意（摘自 `README.md`）

- 章节：依赖、安装与部署、API

## 建议阅读顺序

1. `README.md`
2. `wwwroot/`

