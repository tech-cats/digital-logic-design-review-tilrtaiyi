# 数字逻辑设计复习课件 · GitHub Pages 版

这是从原来的大型单文件网页拆分出的完整静态站点，适合直接放进 GitHub 仓库并开启 GitHub Pages。无需构建、Node.js、数据库或 Git LFS。

- 121 页复习讲解，覆盖原来的全部章节、方法与例题。
- 612 页原课件图像，分成独立 WebP 文件，按需加载。
- 15 份完整原课件，可以通过网页下载。
- 10 道原习题精讲、交互实验、25 个拓展链接，以及搜索、笔记、收藏、长文阅读、打印等功能。
- 入口 `index.html` 约 4 KB；最大单文件约 6.4 MB。网站总大小约 96 MB，分散在多个小文件中。

## 上传前看这一点

**上传的是本文件所在的 `github-pages` 文件夹里面的全部内容，让 `index.html` 位于仓库根目录。**

不要再上传父文件夹里的约 129 MB 的旧 `index.html`，也不要把整个 ZIP 直接上传后当作网站使用。ZIP 仅用于打包传输，须先解压，再上传解压出来的站点文件。

需要保留以下结构，不要只上传入口，不要把所有图片放到同一个平级目录：

```text
仓库根目录/
├── index.html                 # 新入口，约 4 KB
├── .nojekyll                  # 关闭 Jekyll 处理
├── .gitignore
├── README.md                  # 本说明
├── source-manifest.json       # 来源名称、页数、原文件校验值
└── assets/
    ├── site.css               # 样式
    ├── app.js                 # 翻页、搜索、交互等逻辑
    ├── data/
    │   ├── course.js          # 121 页讲解与拓展链接
    │   └── sources.js         # 课件名称、图片和原文件的相对路径
    ├── documents/
    │   ├── source-01.pdf
    │   ├── ...
    │   └── source-15.pptx
    └── images/
        ├── source-01/
        │   ├── page-001.webp
        │   └── ...
        ├── ...
        └── source-15/
```

网页上依然显示原来的中文课件名；文件使用编号路径，避免空格、特殊字符和大小写造成的部署问题。

## 推荐上传方法：GitHub Desktop

1. 在 GitHub 新建仓库，或使用已经准备好的仓库。
2. 用 GitHub Desktop 将该仓库克隆到本地。
3. 把这个 `github-pages` 文件夹里的全部内容复制到本地仓库根目录；用这里的小 `index.html` 替换仓库中的旧入口。
4. 在 GitHub Desktop 中提交全部新增/修改文件，再点击 **Push origin**。
5. 按下文开启 GitHub Pages。

这样可以一次提交全部文件，不必逐批上传 612 张图片。不要把 ZIP、旧版大 HTML、`.review-work` 或无关复习资料重复加入仓库。

## 也可以使用 GitHub 网页上传

在仓库的 **Add file → Upload files** 中上传站点内容，并保持文件夹层级。

图片较多，如果网页提示单次文件数量太多，请分批上传：先传入口、脚本、样式、数据和原文件，再逐批上传 `assets/images/source-01` 至 `source-15`。每一份课件的图片都放在自己的子文件夹，最多 64 张。每批均要提交，并确认最终路径为 `assets/images/source-XX/page-YYY.webp`。

可在上传前先在仓库页面进入对应的父目录，再拖入该目录下的文件或子文件夹；上传后检查路径没有重复成 `assets/assets/...`。所有资源上传完成后再访问网站，尚未上传的图片会显示加载失败。

## 开启 GitHub Pages

1. 打开仓库的 **Settings → Pages**。
2. 在 **Build and deployment** 中将 Source 设为 **Deploy from a branch**。
3. Branch 选择你提交文件的分支（通常为 `main`），目录选择 **/ (root)**，然后保存。
4. 等待部署完成，在 Pages 设置页面点击生成的网址。

一般项目仓库的网址形如：

```text
https://你的用户名.github.io/仓库名/
```

如果仓库本身名为 `你的用户名.github.io`，则通常直接访问：

```text
https://你的用户名.github.io/
```

站点使用相对路径，支持以上两种部署位置，无需修改图片、脚本地址。不需要选 GitHub Actions，也不需要运行构建命令。

参考 GitHub 官方说明：

- [配置 Pages 发布来源](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [通过网页添加文件](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

## 本地检查

可以直接双击此文件夹里的 `index.html`。这次拆分使用普通脚本文件和相对图片路径，不依赖 `fetch`，本地预览无需服务器。

如果已安装 Python，也可在本文件夹打开终端，运行：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000/`。

本地使用时保留整个文件夹，不能只复制入口 HTML。在线站点首次访问会请求文字与脚本；翻到知识点或打开原资料时才请求相应图片；点击下载时才请求完整 PDF/PPTX。打印全部讲解时会集中加载所需配图。

## 使用说明与常见问题

- **显示 404**：确认分支与 Pages 目录选择正确，仓库根目录确实有这里生成的 `index.html`，并等待部署完成。
- **文字正常但没有图片**：核对整个 `assets/images` 是否上传，文件名与目录层级是否一致。
- **页面空白或按钮失效**：核对 `assets/app.js`、`assets/data/course.js`、`assets/data/sources.js` 是否全部上传，浏览器是否启用 JavaScript。
- **看到的还是旧页面**：部署完成后强制刷新（Windows 通常为 Ctrl+F5），核对入口是否已替换。
- **收藏、笔记和进度**：依然保存在访问者自己的浏览器，不会自动写回 GitHub。网页的“导出复习记录”可以备份笔记。
- **拓展文章和视频**：仍在新标签页打开，需要联网，部分网站可能要求登录。
- **文件校验**：`source-manifest.json` 列出全部 15 份原文件的 SHA-256；拆分仅改变资源存放方式，原课件二进制内容保持完整。
