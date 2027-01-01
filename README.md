# Yiheng 的个人主页

一个基于 **GitHub Pages** 的永久免费个人站点：无需自建服务器、无需绑卡、零依赖、零构建。

## 在线访问

👉 <https://yiheng2.github.io>

## 项目简介

| 项目 | 说明 |
| --- | --- |
| 托管平台 | GitHub Pages（公开仓库，从 `main` 分支根目录自动发布） |
| 技术栈 | 纯 HTML + 内联 CSS |
| 费用 | 永久免费 |
| 用途 | 个人名片、作品集入口、静态展示页 |

## 目录结构

```text
.
├── index.html   # 站点首页
└── README.md    # 项目说明
```

## 修改页面

1. 在仓库中点击 `index.html`，再点击右上角的铅笔图标进入编辑。
2. 修改标题、简介或配色样式。
3. 滚动到页面底部，填写提交说明并点击 **Commit changes（提交更改）**。
4. 等待约 1–2 分钟，刷新 <https://yiheng2.github.io> 即可看到更新。

## 本地预览

直接用浏览器打开 `index.html`；或者在仓库目录启动一个本地服务：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 绑定自定义域名（可选）

如果你已有域名，可在仓库 **Settings → Pages → Custom domain** 中填写，并在域名解析处添加一条 `CNAME` 记录指向 `yiheng2.github.io`。GitHub 会自动签发并续期免费 HTTPS 证书。

## 关于 Codespaces

本仓库也可以直接在 GitHub Codespaces 中打开，获得一个带 Linux 终端的云端开发环境；个人账号每月包含免费时长，闲置后自动停止，适合临时开发与预览。

## 说明

本项目为个人主页，内容可自由修改和扩展。
