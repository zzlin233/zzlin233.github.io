# ZZLin's Wiki：项目上下文与维护手册

本文件用于在新对话或上下文压缩后恢复项目背景。维护前先阅读本文件，再查看工作区状态、相关源码及用户最新要求；用户最新要求优先。这里保存长期约定与重要决策，不记录临时尝试或逐步操作日志。

## 项目目标与授权

- 这是用户 `zzlin233` 的个人博客。用户希望长期由 Codex 协助维护：提供内容和图片后，协助组织、撰写、排版、验证并发布文章。
- 用户发来写作素材并要求写博客时，默认完成从整理到发布的完整流程；若用户明确要求草稿、审阅或暂不发布，按该次要求执行。不因更换对话或上下文压缩重复索要已有授权。
- 使用自然、地道的中文，保留作者观点、语气、技术术语与事实边界。可以改善结构、标题、衔接和表达；不虚构经历、实验结果、数据、来源或引语。有影响文章结论的缺失信息时，针对性询问。
- 当前目标是维护现有博客与文章，不主动改版、替换框架、删除示例文章或修改既有观点；这些变动须另有用户要求。

## 仓库与站点

| 项目 | 当前值 |
| --- | --- |
| 仓库 | https://github.com/zzlin233/zzlin233.github.io |
| 线上网址 | https://zzlin233.github.io/ |
| Windows 本地根目录 | `C:\Users\Ethan\Documents\ChatGPT\wiki` |
| Git 远端 / 发布分支 | `origin` / `main` |
| 站点标题 | `ZZLin's Wiki` |
| 作者 | `zzlin233` |
| 文章时区 | `Asia/Shanghai`，日期显式使用 `+0800` |
| 文章许可 | CC BY-NC-SA 4.0，沿用现有配置 |

本地路径可能随环境改变，操作前确认仓库根目录。Git 凭据由系统的 Git Credential Manager 管理，不将凭据、令牌写入仓库或文档。

## 技术结构与关键文件

站点采用 Jekyll + GitHub Pages，沿用现有极简中文主题：蓝黑配色、顶部毛玻璃导航、响应式排版。无需 Node.js 构建。Markdown 使用 kramdown/GFM，代码高亮使用 Rouge，公式通过 MathJax 加载。

英文正文使用 Kalam，标题与站点名使用 Merienda One，代码及日期使用 Fira Mono，与 jyywiki.cn 的英文字体一致。三款字体的拉丁字形 WOFF2 子集和各自的 SIL OFL 许可保存在 `assets/fonts/`，由 `assets/css/style.scss` 加载；中文沿用原有字体回退顺序。调整字体时保留中文设置，新增字体文件须一并保留许可。

| 路径 | 用途 |
| --- | --- |
| `_config.yml` | 站点信息、导航、URL、默认作者、文章链接规则及构建排除项 |
| `_posts/` | 已发布文章，Markdown + YAML front matter |
| `assets/img/` | 站点图片；新增文章图片按下文分目录保存 |
| `_layouts/`、`_includes/` | 页面模板、文章元信息、导航、页脚与 MathJax |
| `assets/css/style.scss` | 全站样式 |
| `assets/js/main.js` | 提示卡片等浏览器端交互 |
| `index.html`、`archive.html`、`tags.html` | 首页、归档、标签页；文章由 Jekyll 自动汇总 |
| `about.md`、`feed.xml`、`404.html` | 关于、RSS、404 |
| `Gemfile` | 使用 `github-pages` 依赖集合与 `webrick`，用于本地运行 |
| `.github/workflows/pages.yml` | 推送 `main` 后构建并发布的 GitHub Actions 工作流 |
| `README.md` | 主题通用使用说明与本项目维护入口 |

`PROJECT.md` 和 `AGENTS.md` 属于仓库维护文档，由 `_config.yml` 排除，不应生成到公开网站。排除仅影响网站输出；公开 GitHub 仓库中的源文件仍然可见。

## 文章与图片约定

### 文件名和元信息

文章路径：`_posts/YYYY-MM-DD-short-slug.md`。优先使用简短、稳定的英文小写 slug，词间用连字符。标题使用中文或用户指定名称。文件名日期与 front matter 日期保持一致；未指定发布日期时，按上海时区的实际发布时间填写，不使用未来日期冒充已发布。

```markdown
---
title: "文章标题"
date: 2026-11-22 20:00:00 +0800
tags: [随笔]
math: false
---

开篇说明文章要讨论的问题，再根据内容安排小节。
```

上面的时间只是格式示例，创建时替换。默认布局为 `post`，默认作者为 `zzlin233`，由 `_config.yml` 提供；如需单篇覆盖，再显式填写 `layout`、`author`。有公式时不写 `math: false`，或设置 `math: true`。标签复用现有分类，确有需要再新增。

固定链接格式为 `/:year/:month/:day/:title.html`。修改已发布文章的文件名、slug 或日期会影响链接，须先考虑旧链接兼容，不随意重命名。未来日期的文章默认不会被常规 Jekyll 构建发布；`_drafts/` 草稿也不应混入正式发布。

### 正文组织

- 标题由模板输出，正文从引言和二级标题开始，避免重复一级标题。
- 按素材组织问题、背景、观点、方法、示例和结论，不强行套用固定结构或添加空泛总结。
- 使用带语言标记的代码块、必要的表格和图片说明；核对引用和外部链接。涉及需要核实的事实时查验来源，区分作者个人观点和可验证事实。
- 素材中的原话、数字、代码和技术结论先核实再改写，存在歧义时保留原意并向用户澄清。
- 展示 Liquid 语法时使用 Jekyll 的 raw/endraw 标签包裹，避免模板引擎误解析。原有主题支持数学公式、脚注与 emoji 提示卡片，具体格式见 `README.md`。

### 图片

新增文章图片放在 `assets/img/posts/YYYY-MM-DD-short-slug/`，使用能说明内容的简短文件名，例如 `architecture.png`、`result-01.jpg`。先核对用户提供的原图与文章段落的对应关系，保留清晰度和完整信息；必要的缩放或压缩不覆盖唯一原图，不主动改动图中事实。

正文引用格式：

```text
![说明图片内容的替代文本]({{ '/assets/img/posts/YYYY-MM-DD-short-slug/architecture.png' | relative_url }})
```

按需补充图注和来源；不要依赖本机绝对路径、临时附件地址或需要登录才能访问的图片地址。图片随文章一起提交，检查文件名大小写与引用完全一致。

## 一次写作到发布的完整流程

1. 阅读本文件，确认用户本次素材、图片、目标读者、语气和是否要求仅草稿。检查 `git status` 与远端更新，保留用户未提交的修改；工作区干净时可执行 `git pull --ff-only origin main`，有冲突先处理，避免覆盖。
2. 根据素材拟定标题与结构，完成文章，整理图片。对关键事实或关键取舍有疑问时提出具体问题，其余可独立完成的工作继续推进。
3. 检查 front matter、文件名日期、标签、图片引用、代码块、公式与链接；运行 Jekyll 构建并检查生成页面。
4. 本地预览文章、首页、归档和标签入口，核对排版、图片、窄屏表现及上一篇/下一篇；涉及公式或交互时检查浏览器端呈现。
5. 查看差异，仅提交本次需要的文件。提交说明概括文章或维护变更；推送 `main` 触发发布。遵循会话或项目明确指定的分支/PR流程，不在存在不同约定时擅自绕过。
6. 检查对应提交的 Actions 构建和部署均成功，再访问线上文章与图片，确认标题、正文、作者和链接正确。`git push` 成功不等于发布成功。
7. 向用户返回文章地址、简短改动与验证结果；若发布失败，明确失败环节并继续修复。只有改变长期约定、目录、工具链或发布方式时才更新本文件。

## 本地构建与预览

原生 Ruby 环境按 `Gemfile` 安装依赖：

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll build --trace
bundle exec jekyll serve --host 127.0.0.1 --port 4000
```

本地预览地址为 `http://127.0.0.1:4000/`，构建输出在 `_site/`。`vendor/`、`_site/` 和 Jekyll 缓存不提交；Bundler 的本机配置 `.bundle/` 也不提交。当前仓库忽略 `Gemfile.lock`，沿用 GitHub Pages 的依赖集合，不随意切换到不兼容的 Jekyll 大版本。

Windows 可以使用现有 WSL `Ubuntu` 执行上述命令，仓库对应路径为 `/mnt/c/Users/Ethan/Documents/ChatGPT/wiki`；运行前确认 Ruby/Bundler 是否已经安装及当前依赖状态。禁止将尚未成功执行的命令或尚未检查的页面记成已验证。

本机 WSL 已安装 Ruby 3.2.3 与 Bundler 2.4.20。如果当前网络仅提供 `ALL_PROXY`，而 Bundler 连接 RubyGems 超时，可在该次终端中将 `http_proxy` 和 `https_proxy` 设为现有 `ALL_PROXY` 的值后重试；不在文档中记录代理凭据，不改全局网络设置。

**本地依赖状态与替代验证：**2026-11-23 接管时，RubyGems 依赖下载未能稳定完成，因此尚不能宣称本机 `bundle exec jekyll build/serve` 已可用。本次已成功运行 GitHub Pages 的真实构建与部署，并下载同一提交的 `github-pages` artifact，解压其中的 `artifact.tar` 到本地 `_site/`，核对生成页面。今后若本地依赖仍受网络影响，可使用这一方式验证正式构建输出；本地源文件有修改后，必须重新构建，旧 artifact 不能代表新源码。

下载构建产物可在对应成功运行的 Actions 页面完成；下载文件放在忽略目录中，不提交。预览已解压的静态产物可在仓库根目录运行：

```powershell
& 'C:\Users\Ethan\anaconda3\python.exe' -m http.server 4000 --bind 127.0.0.1 --directory _site
```

此方式不监听源码、不执行 Jekyll，适合检查已构建页面。使用完成后停止预览服务。

## 发布机制与检查

- 已有工作流 `.github/workflows/pages.yml` 在推送 `main` 或手动触发后运行，使用 `actions/jekyll-build-pages` 构建、上传 Pages artifact，再由 `actions/deploy-pages` 部署。
- 2026-11-23 通过已认证的 GitHub Pages API 确认，当前实际配置为 `build_type: legacy`，来源为 `main` 分支的 `/` 根目录。即当前采用分支发布；仓库里同时保留 Actions 发布工作流。历史上同一提交有两类成功运行记录，本次沿用原设置，不另行切换发布源。以后若调整，先读取实际设置再统一来源，避免引入中断。
- 检查记录须与本次提交 SHA 对齐。可通过仓库 Actions 页面查看，也可读取公开接口 `https://api.github.com/repos/zzlin233/zzlin233.github.io/actions/runs`；匿名接口有速率限制，控制轮询频率。
- 若 Windows Git HTTPS 偶发连接重置，可在单次命令使用 `git -c http.version=HTTP/1.1 ...` 重试；不因此改动全局网络配置或绕过证书检查。
- 必查：站点和文章 HTTP 正常、图片加载、首页/归档/标签能找到文章、作者不出现占位值、维护文档不出现在 `_site/`。构建成功后还需关注线上缓存与实际部署结果。

## 初始接管记录与长期决策

- 2026-11-22：将已有仓库拉取到上述本地根目录，沿用 Jekyll、现有主题、文章与发布工作流，不重新建站。
- 接管时站点可以访问，已有四篇文章：`2024-11-09-deploy-to-github-pages.md`、`2025-05-20-welcome.md`、`2025-06-18-markdown-cheatsheet.md`、`2026-09-14-ai.md`。保留既有内容；后续文章清单以仓库为准。
- 将默认文章作者从主题占位值 `Your Name` 修正为 `zzlin233`，使未指定作者的文章正确署名。
- 2026-11-23 接管验证：正式构建和部署成功；四篇现有文章、首页、归档、标签、样式与示例图片线上访问正常；已检查构建产物中的内部资源引用、文章作者和维护文档排除情况。后续发布仍按当次提交重新验证。
- 用户已明确要求建立本文件，无需再次征求创建许可。根目录 `AGENTS.md` 尚未创建；如未来需要新增项目特有的长期约束，按用户要求先征得同意，勿将临时任务流水写入其中。
