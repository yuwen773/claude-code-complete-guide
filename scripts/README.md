# PDF 导出脚本

## 依赖安装

```bash
npm install puppeteer pdf-lib
```

> 注意: Puppeteer 需要下载 Chromium（约 150MB），国内可能较慢。可使用镜像:
> ```bash
> PUPPETEER_DOWNLOAD_HOST=https://npmmirror.com/mirrors npm install puppeteer
> ```

## 使用方法

### 1. 启动 docsify 服务

终端 1:
```bash
docsify serve docs
```

### 2. 运行导出脚本

终端 2:
```bash
node scripts/export-pdf.js
```

## 配置修改

编辑 `scripts/export-pdf.js` 中的 `CONFIG` 对象:

```javascript
const CONFIG = {
  baseUrl: 'http://localhost:3000',  // 修改为你的服务地址
  outputPath: './claude-code-complete-guide.pdf',  // 输出路径
  tempDir: './temp-pdfs',
  waitTime: 2000,       // 页面渲染等待时间(ms)
  pageTimeout: 30000,   // 单页超时(ms)
};
```

## 输出

- 生成单个 PDF 文件，包含所有 114 页内容
- 自动添加页码
- 保留原文档样式和图片
