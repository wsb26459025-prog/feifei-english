# 菲菲学英语 - 部署指南

## 📦 项目结构

```
workspace/
├── src/              # 源代码
├── dist/             # 构建产物（已生成）
├── package.json      # 项目配置
├── vite.config.ts    # Vite 配置
├── tailwind.config.js
├── tsconfig.json
└── DEPLOYMENT.md     # 本文件
```

## 🚀 部署方式

### 方式一：Vercel（推荐，最简单）

1. **准备代码**
   ```bash
   # 将代码推送到 GitHub/GitLab/Bitbucket
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin <your-repo-url>
   git push
   ```

2. **部署到 Vercel**
   - 访问 https://vercel.com
   - 导入你的 GitHub 仓库
   - Vercel 会自动检测到这是一个 Vite 项目
   - 点击 "Deploy"
   - 等待几分钟，即可获得在线访问地址

### 方式二：Netlify

1. **构建项目**
   ```bash
   npm run build
   ```

2. **部署到 Netlify**
   - 访问 https://netlify.com
   - 点击 "Add new site" → "Deploy manually"
   - 上传整个 `dist` 文件夹
   - 或者连接 Git 仓库自动部署

### 方式三：GitHub Pages

1. **安装 gh-pages**
   ```bash
   npm install -D gh-pages
   ```

2. **修改 package.json**
   ```json
   {
     "scripts": {
       "deploy": "gh-pages -d dist"
     }
   }
   ```

3. **部署**
   ```bash
   npm run build
   npm run deploy
   ```

### 方式四：传统服务器（Nginx/Apache）

1. **构建项目**
   ```bash
   npm run build
   ```

2. **上传 dist 文件夹**
   将 `dist` 文件夹的内容上传到你的服务器

3. **配置 Nginx**
   ```nginx
   server {
     listen 80;
     server_name your-domain.com;
     root /path/to/dist;
     index index.html;

     location / {
       try_files $uri $uri/ /index.html;
     }
   }
   ```

4. **配置 Apache**
   创建 `.htaccess` 文件：
   ```apache
   <IfModule mod_rewrite.c>
     RewriteEngine On
     RewriteBase /
     RewriteRule ^index\.html$ - [L]
     RewriteCond %{REQUEST_FILENAME} !-f
     RewriteCond %{REQUEST_FILENAME} !-d
     RewriteRule . /index.html [L]
   </IfModule>
   ```

### 方式五：Docker

1. **创建 Dockerfile**
   ```dockerfile
   FROM node:20-alpine AS builder
   WORKDIR /app
   COPY package*.json ./
   RUN npm install
   COPY . .
   RUN npm run build

   FROM nginx:alpine
   COPY --from=builder /app/dist /usr/share/nginx/html
   EXPOSE 80
   CMD ["nginx", "-g", "daemon off;"]
   ```

2. **构建和运行**
   ```bash
   docker build -t feifei-english .
   docker run -p 8080:80 feifei-english
   ```

## 📋 本地预览构建结果

```bash
npm run preview
```

访问 http://localhost:4173 查看生产版本

## 🎯 项目特点

- ✅ React 18 + TypeScript
- ✅ Vite 构建（快速
- ✅ Tailwind CSS 样式
- ✅ 响应式设计
- ✅ 单页面应用（SPA）
- ✅ 所有资源静态可部署

## 🔧 环境变量

如需配置环境变量，创建 `.env` 文件：
```env
VITE_API_URL=https://your-api.com
```

## 📱 浏览器支持

- Chrome (最新版)
- Firefox (最新版)
- Safari (最新版)
- Edge (最新版)

## 🆘 常见问题

**Q: 部署后刷新页面 404？**
A: 需要配置服务器的重定向规则，将所有路由指向 index.html

**Q: 图片资源加载失败？**
A: 检查 public 文件夹的资源路径是否正确

**Q: 如何修改网站标题？**
A: 编辑 `index.html` 中的 `<title>` 标签
