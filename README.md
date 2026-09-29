# 智能垃圾分类系统

一个集目标检测、垃圾分类科普与 AI 问答于一体的综合系统，包含 PyQt5 桌面端和 Vue3 网页端两部分。

- 桌面端：基于 PyQt5，负责垃圾图像识别、摄像头实时检测、AI 问答助手和历史记录管理。
- 网页端：基于 Vue3 + Flask，提供垃圾分类查询、环保资讯、答题测验、反馈统计、附近垃圾桶查询等科普功能。
- 数据层：MySQL 数据库存储用户、检测历史、反馈和题库数据，通过用户 ID 实现多端数据隔离与共享。

## 功能特性

### 桌面端（PyQt5）

- 垃圾目标检测：基于 YOLO 模型，支持本地图片检测与摄像头实时检测，可调节置信度阈值。
- 检测结果展示：显示检测框、目标数量、平均置信度和处理耗时，并给出垃圾分类建议。
- 检测历史管理：自动保存检测记录，支持分页查看、筛选、删除、导出图片和清理旧记录。
- AI 问答助手：基于 Ollama 本地大模型，回答垃圾分类相关问题。
- 用户体系：支持匿名设备登录与真实账号登录，数据按用户隔离。

### 网页端（Vue3 + Flask）

- 垃圾分类查询：支持关键词搜索，返回垃圾分类、投放说明等详细信息。
- 环保资讯：展示环保相关新闻资讯。
- 答题测验：从题库随机抽取题目进行垃圾分类知识测验。
- 反馈统计：用户可对检测结果提交反馈，并查看准确率、满意度等统计。
- 附近垃圾桶：基于高德地图 API 查询附近的垃圾站、废品回收点等设施。
- 用户中心与管理后台：支持个人信息查看、密码修改，管理员可管理用户和查看系统统计。

## 系统架构

```
raicom-1/
├── main.py                      # 桌面端入口
├── init_database.py             # 数据库初始化脚本
├── device_manager.py            # 设备识别与用户管理
├── check_detection_records.py   # 检测记录检查脚本
├── requirements.txt             # Python 依赖
├── window/                      # PyQt5 界面
│   ├── main_window.py           # 主窗口
│   ├── history_window.py        # 历史记录窗口
│   ├── login_dialog.py          # 登录对话框
│   └── styles.py                # 统一样式配置
├── detection/                   # 目标检测模块
│   ├── detection_page.py        # 检测页面
│   ├── detection_worker.py      # 图片检测线程
│   ├── webcam_worker.py         # 摄像头检测线程
│   └── utils.py                 # 垃圾分类映射
├── question/                    # 问答与题库
│   ├── knowledge_base.py        # AI 问答助手界面
│   └── question_bank.py         # 垃圾分类题库
├── ollama/                      # Ollama 大模型客户端
│   ├── ollama_client.py         # API 客户端
│   ├── deepseek_config.py       # 模型配置与提示词
│   └── start_ollama.py          # Ollama 启动脚本
├── database/                    # 数据库模块
│   ├── db_manager.py            # MySQL 连接与管理
│   └── history_manager.py       # 历史记录管理
├── web/                         # 网页端
│   ├── backend/app.py           # Flask 后端 API
│   └── frontend/                # Vue3 前端
└── md/                          # 开发说明文档
```

## 环境要求

- Python 3.8 及以上
- Node.js 16 及以上
- MySQL 5.7 及以上（或 8.x）
- Ollama（可选，用于 AI 问答功能）
- 支持 CUDA 的 NVIDIA 显卡（可选，用于加速模型推理）

## 安装与配置

### 1. 安装 Python 依赖

```bash
cd raicom-1
pip install -r requirements.txt
```

其中 PyTorch 需要 CUDA 版本，可按需安装：

```bash
pip install torch torchvision torchaudio -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 2. 配置数据库

默认数据库配置位于 `raicom-1/database/db_manager.py`，可根据实际情况修改：


启动 MySQL 服务后，初始化数据库（自动创建数据库、表并导入题库）：

```bash
cd raicom-1
python init_database.py
```

### 3. 安装前端依赖

```bash
cd raicom-1/web/frontend
npm install
```

### 4. 配置 Ollama（可选）

AI 问答功能依赖 Ollama 服务，需要先安装并启动 Ollama，然后拉取模型：

```bash
ollama serve
ollama pull deepseek-r1:1.5b
```

模型与提示词配置位于 `raicom-1/ollama/deepseek_config.py`，默认使用 `deepseek-r1:1.5b`。

## 运行方式

系统由三部分组成，建议按以下顺序启动：

### 1. 启动 Flask 后端

```bash
cd raicom-1/web/backend
python app.py
```

后端运行于 `http://localhost:5000`。

### 2. 启动 Vue3 前端

```bash
cd raicom-1/web/frontend
npm run dev
```

前端运行于 `http://localhost:5173`，通过 Vite 代理将 `/api` 请求转发到后端。

### 3. 启动 PyQt5 桌面端

```bash
cd raicom-1
python main.py
```

> 说明：桌面端启动时会自动向后端发起设备登录，请确保后端服务已启动。若后端未启动，桌面端仍可使用，但检测历史、用户数据等功能不可用。

## 使用说明

### 桌面端

1. 启动后系统会自动以匿名设备用户身份登录。
2. 点击侧边栏「识别检测」，加载 YOLO 模型文件（如 `best.pt`）。
3. 选择「图片检测」或「摄像头检测」模式，调节置信度后开始检测。
4. 检测结果会展示垃圾分类信息，可通过「询问 AI 助手」跳转到问答页面。
5. 「检测历史」页面可查看、筛选、删除和导出历史记录。
6. 点击侧边栏「登录账号」可登录真实账号，登录后数据与网页端共享。

### 网页端

1. 访问 `http://localhost:5173`，注册或登录账号。
2. 「垃圾分类查询」支持关键词搜索，返回分类与投放建议。
3. 「答题测验」随机抽取题目进行垃圾分类知识测试。
4. 「环保资讯」展示环保相关新闻。
5. 「附近垃圾桶」根据定位查询附近的环卫设施。
6. 管理员账号登录后可进入「管理后台」查看用户列表和系统统计。

## 数据库说明

系统使用 MySQL，包含以下数据表：

| 表名 | 说明 |
| --- | --- |
| `users` | 用户表，包含注册用户、匿名设备用户和角色信息 |
| `detection_history` | 检测历史表，存储检测结果、图片和置信度 |
| `detection_feedback` | 反馈表，存储用户对检测结果的反馈 |
| `quiz_questions` | 题库表，存储垃圾分类题目 |

检测历史、反馈等数据均通过 `user_id` 关联，实现不同用户之间的数据隔离。

## 第三方服务

系统集成了以下第三方 API，密钥配置位于 `raicom-1/web/backend/app.py`：

- 天行数据 API：用于垃圾分类查询和环保资讯获取。
- 高德地图 API：用于附近垃圾桶查询、地理编码和逆地理编码。

使用前请替换为自己的 API Key，以免受到调用次数限制。

## 模型说明

目标检测模型基于 Ultralytics YOLO 训练，默认训练参数见 `args.yaml`，训练得到的模型文件为 `best.pt`。检测类别与垃圾分类的映射关系定义在 `raicom-1/detection/utils.py` 中。

## 常见问题

1. 后端提示数据库连接失败：请确认 MySQL 服务已启动，且 `db_manager.py` 中的账号密码正确。
2. 桌面端提示无法连接后端：请确认 Flask 后端已通过 `python app.py` 启动。
3. AI 问答显示未连接：请确认 Ollama 服务已启动，并已拉取对应模型。
4. 模型检测无结果：请确认已加载正确的 YOLO 模型文件，并适当降低置信度阈值。
