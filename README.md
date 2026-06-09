# 质量数据分析系统 — Vercel 部署指南

## 概述

本版本将后端代理从 Railway 迁移到 Vercel Serverless Functions，**永久免费**，不会因额度问题停用。

**技术架构**：
- **前端**：HTML 单文件（`index.html`），Vercel 静态托管
- **后端代理**：Python Flask + Vercel Serverless Functions（`api/index.py`）
- **数据源**：腾讯文档在线表格（通过 MCP HTTP API 读取）

---

## 部署步骤

### 第一步：准备 GitHub 仓库

1. 登录 GitHub：https://github.com
2. 创建一个新仓库（或复用已有仓库 `xiaojage/quality-proxy`）
3. 仓库名称建议：`quality-proxy-vercel`

### 第二步：上传代码到 GitHub

1. 在本地电脑上找到 `vercel-deploy` 文件夹：
   ```
   D:\WorkBuddy\2026-06-05-17-31-27\vercel-deploy\
   ```

2. 文件夹结构应如下：
   ```
   vercel-deploy/
   ├── api/
   │   └── index.py          # 后端代理（Vercel Functions）
   ├── index.html            # 前端页面
   ├── vercel.json           # Vercel 路由配置
   ├── requirements.txt      # Python 依赖
   └── README.md            # 本文件
   ```

3. 在 GitHub 仓库页面，点击 **Add file** → **Upload files**
4. 将 `vercel-deploy` 文件夹内的**所有文件和文件夹**拖拽上传
   - 注意：保持 `api/` 目录结构
5. Commit message 填写：`上传 Vercel 部署文件 v4.0`
6. 点击 **Commit changes**

### 第三步：部署到 Vercel

1. 打开 Vercel 控制台：https://vercel.com/dashboard
2. 点击 **Add New Project**
3. 在 **Import Git Repository** 区域，找到你的 GitHub 仓库
4. 点击 **Import**（可能需要授权 Vercel 访问 GitHub）
5. 配置项目：
   - **Framework Preset**: `Other`
   - **Root Directory**: 留空（或 `./`，如果仓库根目录就是项目根目录）
   - **Build Command**: 留空
   - **Output Directory**: 留空
6. 点击 **Environment Variables** 展开，逐个添加以下变量：

| 变量名 | 值 | 说明 |
|--------|-----|------|
| `TENCENT_DOC_FILE_ID` | `DVHNUbFJWSk5tbE93` | 腾讯文档文件 ID |
| `TENCENT_DOC_MCP_TOKEN` | `972773f139fe41b3a60269baef0356df` | MCP Token（如已过期需重新生成） |
| `PROXY_AUTH_USER` | `admin` | 代理认证用户名 |
| `PROXY_AUTH_PASS` | `700135` | 代理认证密码 |

7. 点击 **Deploy**
8. 等待部署完成（约 1-2 分钟）

### 第四步：获取 Vercel 域名并更新前端配置

1. 部署成功后，Vercel 会显示一个访问地址，类似：
   ```
   https://quality-proxy-vercel-xxx.vercel.app
   ```
   点击 **Visit** 可以预览。

2. **记录这个域名**，下一步需要用到。

3. **更新前端 HTML 中的代理地址**：
   - 在 GitHub 仓库中点击 `index.html`
   - 点击右上角 **✏️ 铅笔图标**（Edit this file）
   - 按 `Ctrl+F` 搜索 `PROXY_BASE`
   - 找到这一行：
     ```javascript
     const PROXY_BASE = 'https://web-production-eed1a.up.railway.app';
     ```
   - 修改为 Vercel 域名：
     ```javascript
     const PROXY_BASE = 'https://quality-proxy-vercel-xxx.vercel.app';
     ```
   - 页面底部填写提交说明：`更新代理地址为 Vercel 域名`
   - 点击 **Commit changes**

4. **等待 Vercel 自动重新部署**（约 30 秒）

### 第五步：验证部署

1. 打开 Vercel 部署的网址
2. 页面加载后，点击 **"🔄 拉取云端数据"** 按钮
3. 等待 5-10 秒
4. **期望结果**：
   - 左上角状态变为 🟢 绿色"在线 · 数据已拉取"
   - 数据表格显示最新内容
   - 与腾讯文档数据一致

---

## 常见问题

### Q1: 部署后页面能打开，但点击"拉取数据"报错？

**可能原因**：
- 环境变量未正确配置
- MCP Token 已过期
- `PROXY_BASE` 地址未更新为 Vercel 域名

**排查步骤**：
1. 打开浏览器开发者工具（F12）→ Console 标签
2. 查看具体错误信息
3. 检查 Vercel 环境变量（Dashboard → Project → Settings → Environment Variables）
4. 确认 `index.html` 中的 `PROXY_BASE` 与 Vercel 域名一致

### Q2: 提示"认证失败"？

**解决方法**：
1. 检查 Vercel 环境变量 `PROXY_AUTH_USER` 和 `PROXY_AUTH_PASS`
2. 确认前端 `PROXY_AUTH` 中的用户名密码与环境变量一致

### Q3: 数据拉取很慢（超过 10 秒）？

**原因**：Vercel Serverless Functions 有 10 秒执行超时限制，如果腾讯文档数据量大可能会超时。

**解决方法**：
- 减少单次拉取的子表数量（修改 `api/index.py` 中的 `get_sheet_list()`）
- 或分批拉取（需要修改代码逻辑）

### Q4: 如何更新代码？

1. 在 GitHub 仓库中修改对应文件
2. Vercel 会自动检测变更并重新部署
3. 约 30 秒后在 Deployments 页面看到新部署

---

## 与 Railway 方案对比

| 对比项 | Railway (旧方案) | Vercel (新方案) |
|--------|------------------|-----------------|
| **费用** | ⚠️ 免费版 $5 额度限制 | ✅ 永久免费 |
| **停用风险** | ⚠️ 额度用完后停止 | ✅ 无额度限制 |
| **冷启动** | ❌ 无冷启动 | ⚠️ 首次请求慢 1-2 秒 |
| **执行超时** | 无限制 | ⚠️ 10 秒限制 |
| **Python 支持** | ✅ 原生支持 | ✅ 通过 Functions 支持 |
| **缓存持久化** | ✅ 内存缓存持久 | ❌ 每次请求后重置 |

> **注意**：Vercel Serverless Functions 的缓存（DATA_CACHE）在每次请求后会重置，所以实际上每次点击"拉取数据"都会重新从腾讯文档拉取（不会使用缓存）。这在免费场景下是可以接受的，但会比 Railway 方案慢一些。

---

## 技术说明

### 文件结构

```
vercel-deploy/
├── api/
│   └── index.py          # Flask 应用，Vercel 自动识别为 Serverless Function
├── index.html            # 前端页面
├── vercel.json           # 路由配置：/api/* → api/index.py，其他 → index.html
├── requirements.txt      # Python 依赖（Flask, requests）
└── README.md            # 本文件
```

### 路由配置（vercel.json）

```json
{
  "routes": [
    { "src": "/api/(.*)", "dest": "/api/index.py" },
    { "src": "/(.*)", "dest": "/index.html" }
  ]
}
```

- 所有 `/api/*` 请求 → 由 `api/index.py` 处理
- 其他所有请求 → 返回 `index.html`（前端页面）

---

## 维护指南

### 检查服务状态

访问：`https://你的域名.vercel.app/api/status`

期望返回：
```json
{
  "configured": true,
  "token_valid": true,
  ...
}
```

### Token 过期处理

与 Railway 方案相同：
1. 登录腾讯文档开发者平台重新生成 Token
2. 在 Vercel Dashboard → Project → Settings → Environment Variables 中更新
3. Vercel 会自动重新部署

---

## 完成！

部署成功后，你的质量数据分析系统就**永久免费**运行了！🎉

访问地址：`https://你的项目名称.vercel.app`
