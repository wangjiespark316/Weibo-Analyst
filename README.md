# Weibo-Analyst · 微博舆情分析 Dashboard

![Python](https://img.shields.io/badge/Python-3-3776AB)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688)
![Vue](https://img.shields.io/badge/Vue-3-42b883)
![MySQL](https://img.shields.io/badge/MySQL-数据存储-4479A1)
![Demo](https://img.shields.io/badge/Demo-Live-brightgreen)

一条完整的微博舆情分析流水线：从评论采集、分词、词云、情感与 LDA 主题分析，到 FastAPI 接口服务和 Vue 可视化看板，再到定时调度与日报推送——数据怎么进来、怎么算、怎么展示，全在这一个仓库里。

**在线地址**：https://analyst.vertexlab.tech

> 姊妹项目：[weibo-analytics](https://github.com/wangjiespark316/weibo-analytics)（weibo.vertexlab.tech）。本仓库是 analyst 这套以 `step1`–`step11` 分步流水线组织的实现。

## ✨ 功能特性

- **评论采集**：微博帖子与评论批量采集，清洗后入 MySQL（`step1`，建表脚本在 `sql/`）
- **文本处理**：评论清洗与 jieba 分词（`step2`）、词云生成（`step3`，wordcloud + 中文字体）
- **情感分析**：SnowNLP 结合自训练模型与效果评估（`step4`）
- **主题建模**：LDA 主题训练与结果输出（`step5`，scikit-learn）
- **数据分析与报告**：多维分析器 + 报告生成（`step6`）
- **接口服务**：FastAPI 提供热点、关键词趋势、情感、影响力、日报等接口（`step7`，Swagger 在 `/docs`），另含日报生成、飞书多维表格同步等模块
- **可视化看板**：Vue 3 + Vite + Element Plus + ECharts（`step10_agent_app/dashboard/`）
- **调度与推送**：定时任务调度与报告发送（`step9`）、飞书消息推送（`step10` / `step11`）
- **云端部署**：`cloud_deploy/` 提供 Dockerfile 与云端数据库接入，可独立部署 API

## 🔄 流水线一览

| 步骤 | 目录 | 做什么 |
|---|---|---|
| 1 | `step1_comments_spider/` | 微博帖子 / 评论采集，入 MySQL |
| 2 | `step2_comment_segmentation/` | 评论清洗与分词 |
| 3 | `step3_word_cloud/` | 词云生成 |
| 4 | `step4_sentiments/` | 情感分析与模型评估 |
| 5 | `step5_LDA/` | LDA 主题建模 |
| 6 | `step6_data_analysis/` | 数据分析与报告生成 |
| 7 | `step7_api_service/` | FastAPI 接口服务 |
| 8 | `step8_agent_verification/` | Agent 结果校验 |
| 9 | `step9_scheduler/` | 定时调度与报告发送 |
| 10 | `step10_agent_app/` | Agent 应用 + Vue 看板（`dashboard/`） |
| 11 | `step11_feishu_sender/` | 飞书推送 |

## 🚀 快速开始

环境：Python 3、MySQL、Node.js（前端）。

安装 Python 依赖：

```
pip install -r requirements.txt
```

启动后端（FastAPI）：

```
cd step7_api_service
# 复制 config.py.example 为 config.py，填入你的数据库连接
uvicorn main:app --reload
```

启动前端看板：

```
cd step10_agent_app/dashboard
npm install
npm run dev
```

开发态下前端的 `/api` 请求经 Vite 代理到后端。

## 📁 目录结构

```
Weibo-Analyst/
├── step1_comments_spider/    # 采集：微博帖子与评论 → MySQL
├── step2_comment_segmentation/  # 清洗与分词
├── step3_word_cloud/         # 词云
├── step4_sentiments/         # 情感分析
├── step5_LDA/                # LDA 主题建模
├── step6_data_analysis/      # 数据分析与报告
├── step7_api_service/        # FastAPI 接口服务（routers/ 分路由）
├── step8_agent_verification/ # Agent 校验
├── step9_scheduler/          # 定时调度
├── step10_agent_app/         # Agent 应用 + dashboard/ Vue 看板
├── step11_feishu_sender/     # 飞书推送
├── sql/                      # 建表脚本（帖子 / 评论 / 数据集类型）
├── config/                   # 采集配置
├── scripts/                  # 运维脚本（登录保活、健康看门狗等）
├── cloud_deploy/             # 云端部署（Dockerfile）
├── deploy/                   # systemd 部署文件
├── frontend/                 # signal-console 前端
└── requirements.txt          # Python 依赖
```

## 🌐 部署

- 前端：`npm run build` 产物部署到服务器 `/var/www/analyst`，nginx 托管静态页，并将 `/api/` 反向代理到后端。
- 云端：`cloud_deploy/` 提供 Dockerfile 与基于 `DATABASE_URL` 的云端数据库接入方式。
- `analyst.vertexlab.tech` 解析到国内服务器，页面底部含 ICP 备案号。

> 服务器地址、账号、Token、密钥一律不在仓库中记录；本地配置从各目录的 `*.example` 模板复制后填写。

## 📝 后记

这个项目最初是为了一件事：把某个话题下的微博评论批量抓下来，看清大家到底在说什么——高频词、正负面情绪、聊天的主题分布。后来一步步长成了带看板、带日报、带推送的完整流水线，`step` 编号就是它生长的年轮。
