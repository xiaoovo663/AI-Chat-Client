# AI 对话客户端 · AI Chat Client

> 一个开箱即用的纯前端 AI 对话客户端 —— 单文件、零构建、兼容任意 OpenAI 格式接口，支持流式输出、多模态图片、Markdown 渲染、深度思考与网页搜索。

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](#-许可证)
[![HTML](https://img.shields.io/badge/HTML-single--file-orange.svg)](#)
[![OpenAI Compatible](https://img.shields.io/badge/API-OpenAI%20Compatible-10a37f.svg)](#)
[![PWA](https://img.shields.io/badge/PWA-ready-5A0FC8.svg)](#)
[![Live Demo](https://img.shields.io/badge/demo-online-brightgreen.svg)](https://xyq1018.dpdns.org)

---

## 🔗 在线体验

| | |
| --- | --- |
| **🌐 在线体验** | [xyq1018.dpdns.org](https://xyq1018.dpdns.org) |
| **📮 问题反馈** | [admin@xyq1018.dpdns.org](mailto:admin@xyq1018.dpdns.org) |

> 不想部署？直接打开在线体验地址即可使用。遇到 Bug 或有功能建议，欢迎邮件反馈或在 [Issues](../../issues) 中提出。

---

## 📖 项目简介

这是一个**纯前端、无后端、单文件**的 AI 对话网页客户端。你只需要把 `index.html` 丢到任意静态服务器（GitHub Pages / Vercel / Nginx / 甚至本地双击），在侧边栏填上接口地址和 API Key，就能拥有一个功能完整的类 ChatGPT 聊天界面。

所有对话数据、配置均保存在**浏览器本地**（IndexedDB / localStorage），不上传任何第三方服务器。

---

## ✨ 功能特性

### 💬 对话能力
- **流式输出（SSE）** — 逐字打字机效果，带闪烁光标动画
- **随时停止生成** — 一键中断响应，中断内容自动保存
- **智能超时保护** — 首字超时 120s、空闲超时 45s，自动中断并提示
- **自动重试** — 遇到 `429` / `5xx` 自动指数退避重试（最多 2 次）
- **多轮上下文** — 完整对话历史自动携带

### 🧠 模型与参数
- 兼容**任意 OpenAI 格式接口**（DeepSeek / OpenAI / 各类中转 / 本地 Ollama 等）
- 一键**拉取模型列表**，也支持手动输入模型 ID
- 可调节 `temperature`、`top_p`、`max_tokens`
- 自定义**系统提示词（System Prompt）**

### 🖼️ 多模态支持
- 支持上传**多张图片**（自动压缩至 1280px，JPEG 0.85）
- 以 `image_url` 格式发送，需使用 **vision 多模态模型**

### 🔌 DeepSeek 专属能力
- **深度思考**开关（`thinking: { type: 'enabled' }`）
- **网页搜索**开关（`tools: [{ type: 'deepseek_web_search' }]`）
- 自动回传 `reasoning_content` 思维链，保持搜索场景上下文正确
- **DeepSeek 服务状态监控**面板（实时可用性 / 可用率，内置多代理容错）

### 🎨 界面与体验
- 🌗 **深色 / 浅色主题**，跟随系统 + 手动切换，localStorage 记忆
- 📱 **响应式布局**，移动端抽屉式侧边栏
- 🎭 **Markdown 渲染** — 标题、列表、表格、引用、链接
- 💻 **代码高亮**（highlight.js）+ 一键复制按钮
- 🔒 **滑块验证** 启动保护（Session 级，可选跳过）
- 🍞 **Toast 轻提示** 全局反馈

### 📦 数据管理
- **IndexedDB** 存储会话与消息，自动降级 **localStorage**
- 会话列表：新建 / 切换 / 删除
- **导出为 Markdown** / **导出为 JSON**
- 旧版本数据（`aiChatHistory`）自动迁移

### 🛡️ 安全
- Markdown 经 **DOMPurify** 净化
- DOMPurify 不可用时启用**内置降级清洗器**（过滤 script / on* / javascript: 等）
- API Key 仅存本地，不经过任何中间服务

### ⚡ 其他
- **PWA 支持**（`manifest.json` + `sw.js`）
- **零构建**，无 Node.js、无打包工具
- 全中文界面

---

## 🚀 快速开始

### 方式零：直接在线体验（推荐尝鲜）

👉 **<https://xyq1018.dpdns.org>**

无需任何配置，打开即用。

### 方式一：本地直接打开

```bash
git clone https://github.com/<your-name>/<your-repo>.git
cd <your-repo>
# 直接双击 index.html，或使用任意静态服务器
```

> ⚠️ 直接双击打开（`file://` 协议）时，浏览器会因 **CORS 跨域限制** 无法调用 API。
> 建议使用本地服务器或部署上线。

### 方式二：本地静态服务器

```bash
# Python 3
python -m http.server 8080

# 或 Node.js
npx serve .

# 或 VS Code 的 Live Server 插件
```

浏览器访问 `http://localhost:8080`。

### 方式三：一键部署

| 平台 | 说明 |
| --- | --- |
| **GitHub Pages** | 仓库 Settings → Pages → 选择分支 → 完成 |
| **Vercel** | 导入仓库，框架选 `Other`，直接 Deploy |
| **Netlify** | 拖拽项目文件夹到控制台即可 |
| **Cloudflare Pages** | 连接仓库，构建命令留空 |

---

## ⚙️ 使用说明

1. 打开页面，**向右拖动滑块**完成验证
2. 点击左上角 ☰（移动端）或直接使用左侧边栏
3. 填写 **接口地址** 与 **API Key**
4. 点击 🔄 **获取模型列表**，或手动输入模型 ID
5. 点击 **保存配置**
6. 开始对话 🎉

### 常见接口地址示例

| 服务 | 接口地址 |
| --- | --- |
| DeepSeek 官方 | `https://api.deepseek.com/v1` |
| OpenAI 官方 | `https://api.openai.com/v1` |
| 本地 Ollama | `http://localhost:11434/v1` |
| 各类中转 | `https://your-proxy.com/v1` |

> 地址末尾的 `/` 会被自动去除，请勿重复填写 `/chat/completions`。

---

## 🗂️ 配置项说明

| 配置项 | 说明 | 默认值 |
| --- | --- | --- |
| 接口地址 | OpenAI 格式 Base URL | — |
| API Key | 以 `Bearer` 方式发送，可为空 | — |
| 模型 | 从接口拉取或手动输入 | — |
| 系统提示词 | 作为首条 `system` 消息发送 | 空 |
| temperature | 随机性，0 ~ 2 | `0.7` |
| top_p | 核采样，0 ~ 1 | `0.9` |
| max_tokens | 单次最大输出 token 数 | `1024` |

---

## 📁 项目结构

```
.
├── index.html      # 主程序（全部逻辑与样式，单文件）
├── manifest.json   # PWA 应用清单
├── sw.js           # Service Worker（离线缓存）
└── README.md       # 本文档
```

> 除 `index.html` 外，`manifest.json` 与 `sw.js` 均为可选项；
> 缺少它们时应用依然可以完整运行，仅失去 PWA 安装与离线能力。

---

## 🧰 技术栈

| 分类 | 技术 |
| --- | --- |
| 样式 | [Tailwind CSS](https://tailwindcss.com/)（CDN 版）+ 原生 CSS 变量主题系统 |
| 图标 | [Font Awesome 4.7](https://fontawesome.com/) |
| Markdown | [marked](https://marked.js.org/) |
| 安全净化 | [DOMPurify](https://github.com/cure53/DOMPurify) |
| 代码高亮 | [highlight.js](https://highlightjs.org/) |
| 存储 | IndexedDB（主）/ localStorage（降级） |
| 通信 | 原生 `fetch` + `ReadableStream` 解析 SSE |

---

## 🔐 数据与隐私

- ✅ 所有配置（含 API Key）存储在浏览器 `localStorage`
- ✅ 所有对话存储在浏览器 `IndexedDB`（不支持时降级 localStorage）
- ✅ 无任何埋点、统计、上报
- ✅ 无后端服务，请求直接从浏览器发往你填写的接口地址
- ⚠️ 请勿在公共设备上保存 API Key
- ⚠️ 服务状态面板会通过第三方公共 CORS 代理访问 `status.deepseek.com`

---

## ❓ FAQ / 已知限制

<details>
<summary><b>请求一直失败，提示 CORS / Failed to fetch？</b></summary>

浏览器同源策略导致。请确认：
1. 页面已部署到 `http(s)://` 而非 `file://`；
2. 你的 API 服务端允许跨域（`Access-Control-Allow-Origin`）；
3. 使用支持浏览器跨域的中转服务。
</details>

<details>
<summary><b>图片发送失败？</b></summary>

图片输入必须使用支持视觉的模型（vision / 多模态）。普通文本模型会直接报错。
</details>

<details>
<summary><b>深度思考和网页搜索没生效？</b></summary>

这两个参数遵循 DeepSeek 的接口约定：
- 深度思考：`thinking: { type: 'enabled' }`
- 网页搜索：`tools: [{ type: 'deepseek_web_search' }]`

使用第三方中转或其他厂商接口时，参数可能不被识别，请以服务商文档为准。
</details>

<details>
<summary><b>刷新后要重新验证滑块？</b></summary>

验证状态保存在 `sessionStorage`，关闭标签页即失效。这是刻意设计。
</details>

<details>
<summary><b>对话数据会丢吗？</b></summary>

数据存在浏览器本地。清理浏览器数据、使用无痕模式、更换设备都会导致数据丢失。
请善用 **导出 JSON / Markdown** 功能做备份。
</details>

<details>
<summary><b>支持哪些浏览器？</b></summary>

推荐 Chrome / Edge / Firefox / Safari 的**最新两个大版本**。
需支持 `fetch` + `ReadableStream` + `AbortController`（IE 不支持）。
</details>

---

## 🤝 贡献与反馈

欢迎 Issue、PR 与邮件反馈！

- 🐛 **Bug / 功能建议**：[GitHub Issues](../../issues)
- 📮 **邮件反馈**：[admin@xyq1018.dpdns.org](mailto:admin@xyq1018.dpdns.org)
- 🌐 **在线体验**：[xyq1018.dpdns.org](https://xyq1018.dpdns.org)

贡献流程：

1. Fork 本仓库
2. 创建分支：`git checkout -b feature/your-feature`
3. 提交更改：`git commit -m 'feat: add something'`
4. 推送分支：`git push origin feature/your-feature`
5. 提交 Pull Request

提交前请确保不引入构建依赖，保持「单文件、零构建」的核心特性。

---

## 📄 许可证

本项目基于 [MIT License](https://opensource.org/licenses/MIT) 开源。

```
MIT License

Copyright (c) 2025 <Your Name>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## ⚠️ 免责声明

本项目仅作为前端技术演示与个人学习使用，与 DeepSeek、OpenAI 等任何公司**无关联**。
使用者需自行承担 API 调用产生的费用及数据合规责任。
AI 生成内容仅供参考，请自行核实。

---

<div align="center">

**🌐 [在线体验](https://xyq1018.dpdns.org) · 📮 [问题反馈](mailto:admin@xyq1018.dpdns.org)**

**如果这个项目对你有帮助，欢迎点一个 ⭐ Star！**

</div>
