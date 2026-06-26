# my-central-cicd — 中央控制仓

集中管理部署逻辑的 GitHub Actions **可复用工作流**（Reusable Workflow）。  
本仓库本身不触发构建，各业务项目通过 `workflow_call` 调用此模板完成镜像构建与服务器部署。

## 创建步骤

```
1. 电脑本地新建空文件夹
        ↓
2. 创建 .github/workflows/universal-deploy.yml
        ↓
3. 推送代码到 GitHub
```

## 目录结构

```
my-central-cicd/
└── .github/
    └── workflows/
        └── universal-deploy.yml    # 中央部署模板
```

## 推送到 GitHub

```bash
git init
git add .
git commit -m "add central workflow"
git branch -M main
git remote add origin https://github.com/你的用户名/my-central-cicd.git
git push -u origin main
```

## 工作流说明

`universal-deploy.yml` 通过 `workflow_call` 暴露给业务项目调用：

| 参数 | 类型 | 说明 |
|------|------|------|
| `project_name` | input | 项目名称，用于镜像名和容器名 |
| `SERVER_HOST` | secret | 服务器 IP |
| `SERVER_USER` | secret | SSH 用户名 |
| `SERVER_KEY` | secret | SSH 私钥 |

### 执行流程

1. **Checkout** — 检出调用方仓库代码
2. **Generate Tag** — 自动生成 Git Tag
3. **Log in to GHCR** — 登录 GitHub Container Registry
4. **Build and push** — 构建镜像并推送到 `ghcr.io/<owner>/<project_name>:latest`
5. **Deploy** — SSH 到服务器，拉取镜像并启动容器（端口 `8080:8080`）

## 业务项目如何调用

在业务项目的 `.github/workflows/deploy.yml` 中：

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: 你的用户名/my-central-cicd/.github/workflows/universal-deploy.yml@main
    with:
      project_name: my-app
    secrets:
      SERVER_HOST: ${{ secrets.SERVER_HOST }}
      SERVER_USER: ${{ secrets.SERVER_USER }}
      SERVER_KEY: ${{ secrets.SERVER_KEY }}
```

业务项目还需提供自己的 `Dockerfile`，构建上下文来自调用方仓库。
