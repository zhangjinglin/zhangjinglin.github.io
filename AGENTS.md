# 张景林的博客 —— 项目备忘

> 站点：https://zhangjinglin.github.io/
> 仓库：git@github.com:zhangjinglin/zhangjinglin.github.io.git
> 2026-10-23 从 Hexo + NexT.Muse 改造为 Hugo + FixIt

## 一句话架构

```
main 分支   = Hugo 源码（写文章、改配置都在这里）
master 分支 = 构建产物（GitHub Actions 自动写入，**不要手改**）
```

推送 `main` 后，Actions 自动构建并强推到 `master`，GitHub Pages 从 `master` 发布。
**部署成功后有 1~2 分钟的 CDN 延迟**，别急着判断失败。

## 发新文章（日常唯一要做的）

```bash
cd ~/blog/zhangjinglin.github.io

# 新建文件 content/posts/YYYY-MM-slug.md，格式：
# ---
# title: "标题"
# date: 2026-10-23T15:00:00+08:00
# url: "/2026/10/slug/"
# draft: false
# categories: ["随笔"]
# tags: ["标签1", "标签2"]
# ---

git add -A && git commit -m "新文章：xxx" && git push origin main
```

⚠️ **`date` 不能写未来时间**，Hugo 默认不构建未来日期的文章。

## 文章封面图（2026-10-23 做的，两条覆盖模板）

FixIt 原生**不支持**“标题压在封面上”——它的 `featured_image` 只是正文里的一张插图。
现在用两个项目级模板覆盖补上了，**日常只管写 front matter，不用碰代码**。

### 给文章加封面 = 三步

1. 图片放到 **`assets/images/`**（⚠️ 不是 `static/`，放错就没有 webp/srcset 优化）
2. front matter 加两行（**路径不带前导斜杠**，`resources.Get` 才认）：

```yaml
featured_image: "images/xxx.jpg"
featured_image_preview: "images/xxx.jpg"
```

3. 完事。效果：
   - 详情页 → 封面打头、标题/副标题白色压在左下
   - 首页卡片 → `fill 800x336` 裁切缩略图 + 标题压在图上（`home.posts.image_preview` 已开）
   - 自动出 srcset：详情页 800/1200/1600/2000w，卡片 800/1200/1600w，**webp 格式**

### 开关

front matter 写 `cover_overlay: false` → 退回主题原版版式（图在上、标题在下）。
不写就是默认的压图模式。详情页和首页卡片同时生效。

### 涉及的三个文件（升级主题时要同步！）

- `layouts/posts/single.html` — 覆盖主题同名文件，封面提到最前 + 标题入容器
- `layouts/summary.html` — 覆盖首页卡片，标题塞进 `.featured-image-preview`
- `assets/scss/custom.scss` — 浮层定位、渐变遮罩、字号断点

主题里这两个模板改了结构 → 这边要重新复制再改一遍，否则新功能不显示。
文件头都写了警告注释。

⚠️ **主题默认 `params.image.optimise = false`**，不改全局配置；优化是在这两个模板的
图片调用里用 `"Optimise" true` 单独开的。以后新增别的图片调用点，记得同样加。

## 发表文章的完整流程（2026-12-27 改版：封面自动路由 + 默认自动生成正文信息图）

用户定的规矩（2026-12-25 改版）：**封面生成按当前环境的工具能力自动路由，不再走外部豆包网页或其他手工搬运流程。**
- **当前环境有 Nano Banana（或同类内置生图工具）时**：直接用 Nano Banana 生成封面图并裁切压缩上线。
- **当前环境没有可用生图工具时（如 `.99` / OpenCode）**：回退为 SVG 代码生成 + 无头 Chromium 渲染上线。
不要自己去网上找图、不要用占位图、也不要跳过题图。

### ① 找意象（读完全文之后）

从文章里找出**一个具体意象**当视觉母题（不要用“大脑”“齿轮”“知识”这类抽象符号；桌、门、路、窗、椅、灯、电闸这类具体物最合适）。视觉基调固定：

- 目标尺寸 **1920×1011（1.9:1）**，主体严格居中、四周留白，方便详情页横幅裁切，也保证左下角标题压字区干净
- 深炭黑底（`#0d1117` 系）+ 冷青灰环境 + **一抹暖黄光**（光源或高亮元素全局只留一处），对齐站点暗色风格
- 图内**不出现任何文字/字母/水印**（标题由模板压字），避免赛博朋克霓虹、机器人或人物正脸

### ②A 优先路径：Nano Banana 直接生成

当前会话具备 Nano Banana 等内置生图能力时走此路径：

- 按 **16:9** 生成暗色极简编辑风/摄影风或意象图，提示词明确主体居中留白、深炭黑与冷灰暗调、单处暖黄光源、左下角留暗部阴影、无文字/水印/人物/机器人/霓虹
- 将生成图按 **1.9:1** 裁切（优先略多裁底部以避开边角标记）并用 Lanczos 缩至 **1920×1011**、JPEG q86、**≤300KB**，保存到 `assets/images/<slug>.jpg`
- 写入前先看一眼成图是否完整（主体居中、左下压字区干净、无多余文字或水印），再进 ③

### ②B 降级路径：无生图工具时写 SVG 并渲染

当环境无可用生图工具时，将意象抽象为扁平几何剪影（形状、渐变、虚光、暗角、轻微噪点 `feTurbulence`），SVG 源文件存仓库 `assets/covers/<slug>.svg`（进 git，以后改图改源文件重渲染）。本机没有 rsvg/inkscape/cairosvg，用 Playwright 的无头 chromium 截图渲染：

```bash
cd ~/work/blog/zhangjinglin.github.io
HS=$(ls ~/.cache/ms-playwright/chromium_headless_shell-*/chrome-headless-shell-linux64/chrome-headless-shell | head -1)
"$HS" --no-sandbox --hide-scrollbars --window-size=1900,1000 \
  --screenshot=/tmp/cover.png file://$PWD/assets/covers/<slug>.svg
magick /tmp/cover.png -filter Lanczos -resize 1920x -quality 86 assets/images/<slug>.jpg
```

- 目标：宽 1920、比例 1.9:1、JPEG q86、**≤300KB**（纯图形一般 60–200KB）
- 渲染完先 read 一眼图面是否完整（主体没出画、光源位置对），再进 ③

### ③ 自动生成正文信息图并嵌入（2026-12-27 新增，默认执行）

每篇新文章默认制作一张总结全文核心脉络的中文信息图，并直接嵌入正文（仅当用户明确说明“不需要信息图”时跳过）：

- **尺寸与风格**：**1500×2000（3:4 竖版）**高清中文编辑风信息图，暖纸白底（`#f6f4ee` 系）+ 深靛蓝标题栏 + 暖琥珀 / 冷青绿双色强调，底部右对齐保留 `zhangjinglin.github.io` 落款；优先用 **HTML/CSS + 内联 SVG** 渲染（WeasyPrint + `pypdfium2` 或无头 Chromium）导出 JPEG（q90，约 350–550 KB），保证中文字体锐利零错字
- **存放路径**：`static/YYYY/MM/<slug>/infographic.jpg`
- **嵌入位置**：优先插入正文中间的自然转折处（有明确分节的长文也可放在开头引言之后、第一节之前），Markdown 写法：`![<信息图标题>](/YYYY/MM/<slug>/infographic.jpg)`
- **视觉自检**：渲染完成后必须先看图核对一遍，确认无文字截断、无图元遮挡或重叠、无页面溢出，再进 ④

### ④ 写 front matter（不需预览，直接发布）

```yaml
featured_image: "images/<slug>.jpg"
featured_image_preview: "images/<slug>.jpg"
```

**2026-12-17 用户改口：题图处理完、本地 `hugo` 构建通过后直接发布，不再起 `hugo server` 预览、也不等用户确认。下次默认如此；只有用户当次另行要求预览时，才走本节下方的「本地预览」。**

### ⑤ 发布

```bash
sed -i 's/^draft: true/draft: false/' content/posts/<file>.md
git add -A && git commit -m "新文章：<标题>" && git push origin main
```

写完告诉用户：Actions 有 1~2 分钟 CDN 延迟，别急着判断失败。
线上可用 `curl` 直接验：`https://zhangjinglin.github.io/<url>/` 返回 200 且标题正确即成功。

### 记得顺手更新

- 本节上方的「内容现状」篇数
- 文末「变更日志」加一条

## 本地预览

（仅用户当次要求预览时才用；默认直接发布，见步骤 ④）

```bash
cd ~/blog/zhangjinglin.github.io
hugo server --bind 0.0.0.0 --port 1313 --baseURL http://192.168.1.99:1313/
# 访问 http://192.168.1.99:1313/
```

停止：`pkill -f "hugo server"`

## 依赖（本机）

- `hugo`（0.168.0 extended）— `.99` 上从 GitHub release 装（与 CI 同版本），Debian 源只有 0.131 且非 extended
- `dart-sass` 1.106.1 — 官方二进制解压到 `/opt/dart-sass`，软链 `/usr/local/bin/sass`（**必需**，FixIt 的样式是 SCSS，没有它构建直接失败）
- 主题在 `themes/FixIt`，是 **git submodule**，拉仓库要 `git submodule update --init --recursive`

## URL 规则（重要，别破坏）

所有文章 front matter 里都有 **显式 `url`** 字段：

```yaml
url: "/2016/12/FMS01-brew/"
```

**原因**：Hugo 默认把路径转小写，`FMS01-brew` 会变成 `fms01-brew`，导致 2016 年的旧链接失效。
所以**新旧文章都保留显式 `url`**，路径保持 `/YYYY/MM/slug/` 格式。

旧站 36 篇的 URL 已逐一核对，与原站**完全一致**。

## GitHub Actions 的两个坑（已修复，别改回去）

1. **`npm install -g sass` 会崩**
   CI 上报 `got unexpected EOF when executing "sass"` / `connection is shut down`。
   必须用**官方 Dart Sass 二进制**（解压 + 软链到 `/usr/local/bin/sass`）。

2. **`peaceiris/actions-hugo` 的 `extended: true` 不保险**
   可能静默装成普通版，导致 `TOCSS-DART ... not available in your current Hugo version`。
   改成直接下载 `hugo_extended_${VERSION}_linux-amd64.tar.gz`。

## 排查部署失败

**Actions 日志 API 需要 admin 权限，沙箱里拿不到（403）。**
👉 **直接请用户打开 https://github.com/zhangjinglin/zhangjinglin.github.io/actions 贴报错**，不要自己瞎猜。

## 内容现状

- **59 篇**文章：36 篇旧文（2016-02 ~ 2017-05）+ 《十年之后，重新出发》+《古法创新：当 AI 接管数学之后》+《当老师不再敢说「学这个将来有前途」》+《化解费米悖论：为什么宇宙如此安静》+《给 AI 传消息，为什么要重新发明“编码”？》+《如果老白与汉克联手：〈绝命毒师〉里的犯罪经济学与完美洗钱剧本》+《当虚拟现实取代真实世界，人类文明还会继续吗？》+《当“造 AI 的人”变成 AI 自己：为什么最近 AI 突然踩下了“加速踏板”？》+《读完全部文明，就不用给 AI 对齐了吗？》+《不到一年，我的智能体工具箱换了四轮》+《AI 的总闸，该开还是该关？》+《终态2030》：当人类不再需要工作，我们将如何生活？+《硬件与操作系统：从近代史的“刷机”到 AI 时代的社会治理》+《固态电池究竟发展到了什么程度？为什么我认为手机才是检验它的试金石》+《为什么我不相信高智慧 AI 会毁灭人类？——重审“回形针”与“蚂蚁窝”》+《大睡理论（The Big Sleep Theory）：AI 时代，什么时候该“躺平”等下一代？》+《不再被需要，是人类历史发展上最可怕的事情》+《当 AI 智能体开始“信神”：从 Anthropic 集群的忏悔潮看早期起飞》+《两条不同步的曲线：为什么 AI 既是文明拐点，又注定迎来“平淡期”？》+《从齐齐哈尔到丹东：藏在冻土线里的夏天》+《四个大模型押注 2027：共识在裂缝里，分歧在验收标准里》+《2026 年初预测年底交卷：看大方向准的多，猜点位和时间表翻车多》+《从谷歌模型被盗聊起：网安攻防、P≠NP，以及为什么证明“不存在”这么难》
- 旧文从 Hexo 渲染的 HTML 反解为 Markdown，**547 个代码块逐字校验零差异**
- 图片 26 张、PDF 8 个，原样迁移到 `static/`
- **线性代数 8 篇（xxds01-08）**：正文只有一句话，内容全在 PDF 里。
  用户明确说过：**那就是当时的想法，扔在那扔着就好，不要动它**。
- 原站备份：`/home/zjl/blog/backup-original/`（完整 27 条 git 历史）

## 迁移脚本

`/home/zjl/blog/_migrate/`（**不在仓库里**）

- `convert.py` — 单篇 HTML → Markdown
- `migrate_all.py` — 全量迁移 + 代码块数量校验

需要重新迁移时：`python3 migrate_all.py`，它会**覆盖** `content/posts/` 下的文件。
平时用不到，改文章直接在 `content/posts/` 里改 md。

## 站点配置

- `config/_default/hugo.toml` — 站点名、baseURL、时区、语言
- `config/_default/params.toml` — 主题全部参数（1548 行，**原样取自官方 starter**，只改了几处）
  - 已改：`description`、`keywords`、`author`、`header.title/subtitle`（打字机效果开）
  - `home.profile.enable = true`（首页个人简介块）
  - `footer.since = "2016"`
- `config/_default/menus.toml` — 顶部菜单：文章 / 归档 / 分类 / 标签 / 关于
- `config/_default/permalinks.toml` — `/ :year/:month/:slugorcontentbasename /`

## 还欠着的事

- 字体：新站已不再引用 `fonts.googleapis.com`（旧站的加载问题已解决），目前用系统字体栈
- favicon 缺失（`/favicon.ico`、`/favicon-32x32.png` 等），主题模板引用了但仓库里没有
- 评论系统未配置（FixIt 支持 giscus 等多种，需要时再开）
- 搜索：FixIt 内置 Pagefind，已生成 `search.json`，可用

## 变更日志

### 2026-12-30 — 发布《从谷歌模型被盗聊起：网安攻防、P≠NP，以及为什么证明“不存在”这么难》

- 来源：用户提供的随笔成稿（引言 + 四节）：从谷歌 Gemini 4 Carbon / Hydrogen 测试环境被盗聊起，依次分析顶级 MoE 模型部署与权重泄露门槛、网安攻防的四大结构性不对称、P 与 NP 问题的证明路径差异，以及证明“不存在”之难与人类依然需要宗教信仰的五重原因；只做 Markdown 规整（补 front matter、节标题与列表规整），正文一字未改
- 题图 `assets/images/proving-nonexistence.jpg`（深炭黑巨石墙中央一扇微开的沉重铁门 + 门缝透出的一束暖琥珀光），由内置生图工具生成 1344×756 → 1.9:1 裁切并 Lanczos 缩至 1920×1011、JPEG q86、220.0 KB
- 正文引言后嵌入 1500×2000 竖版中文信息图 `static/2026/12/proving-nonexistence/infographic.jpg`（HTML/CSS + 内联 SVG 渲染、425.8 KB，视觉自检无截断重叠）
- 内容现状 58 → 59 篇

### 2026-12-28 — 发布《2026 年初预测年底交卷：看大方向准的多，猜点位和时间表翻车多》

- 来源：用户提供的 2026 年初预测年底复盘成稿（马斯克 8 项拆解、Tomasz Tunguz 9.3/12 与《卫报》、高盛十大经济预测十中六、Four Pillars 12 机构 94 项加密复盘与 Haseeb Qureshi、欧亚集团《2026 十大风险》），只做 Markdown 规整（补 front matter、表格化与列表规整），正文一字未改
- 题图 `assets/images/2026-predictions-review.jpg`（深炭黑石桌上方悬垂的做旧黄铜铅垂线 + 单处暖琥珀顶光），由内置生图工具生成 1344×756 → 1.9:1 裁切并 Lanczos 缩至 1920×1011、JPEG q86、154.8 KB
- 正文引言后嵌入 1500×2000 竖版中文信息图 `static/2026/12/2026-predictions-review/infographic.jpg`（HTML/CSS 渲染、405.2 KB，视觉自检无截断重叠）
- 内容现状 57 → 58 篇

### 2026-12-27 — 开启 Artalk 评论与文章阅读量（自建后端）

- 未迁移博客站点；在 GitHub Pages + Hugo 上外挂动态评论。FixIt `params.toml`：`[comment] enable = true`、`[comment.artalk]` 指向 `server = "https://comments.jiv.cc.cd"`、`site = "张景林的博客"`（`img_upload = false`、关上传），Vercount 脚本地址修正为 `https://www.vercount.one/js`（原地址 301 跳转）。
- 后端：Artalk v2.11.0，部署在 Oracle VPS162（`oracle-161` / `161.33.3.162`）`/opt/artalk/`，systemd 服务 `artalk.service`（专用用户 `artalk` 运行，仅监听 `127.0.0.1:18080`），SQLite 数据在 `/opt/artalk/data/artalk.db`。
- 公网入口：挂在 VPS162 现有 Cloudflare Tunnel `bca98ea7-6b8f-47fc-aa57-e2564603cf17`（`cloudflared-ags2.service`）的 `/root/.cloudflared/config.yml` ingress 最上方（原配置备份为 `config.yml.bak-20261227-142625-artalk`），DNS CNAME `comments.jiv.cc.cd` 走 CF 代理。
- 配置要点：`trusted_domains = ["https://zhangjinglin.github.io"]`（CORS 已实测通过）、`auth.anonymous = true`（昵称免登录评论）、内置 `image` 图形验证码（未开 Turnstile，CF Token 无 Turnstile 权限）、关键词命中转待审核、`body_limit: 2`。
- 管理员账号 `admin`（邮箱 `zhangjinglin@gmail.com`），密码保存在 `.99` 的 `~/.config/artalk/admin.env`（600）；后台地址 `https://comments.jiv.cc.cd`。
- 阅读量由 Artalk `pv_add` 提供（`artalk-visitor-count`），开启 Artalk 后模板自动不再渲染 Busuanzi 单篇 PV；页脚全站 UV/PV 仍用 Vercount，详细来源分析仍看 Umami。

### 2026-12-27 — 发布《四个大模型押注 2027：共识在裂缝里，分歧在验收标准里》

- 来源：用户提供的《2027十大预测-各模型预测原文汇总.md》（Gemini、ChatGPT、Kimi K 3.1 Pro、Claude Sonnet 5.5 各十条，信息截止 2026-12-19），总结改写为约 5000 汉字博客稿：四种下注风格与概率均值、五条共识裂缝、五组正面分歧/对赌（霍尔木兹、美联储年底利率、俄乌 30 天 vs 90 天停火、mRNA 疫苗、AI 算力链口径差）、四种模型性格、2027 验货日历；明确注明背景快照未对齐（布油 110 vs 84 美元）且未逐条外部核查
- 题图 `assets/images/ai-2027-predictions.jpg`（深炭黑房间中央被四根钢索拉住的黄铜指针仪 + 顶部单处暖黄光束，SVG 源 `assets/covers/ai-2027-predictions.svg`）：内置生图工具返回 Invalid credential，按 ②B 降级 SVG + headless Chromium 渲染，1920×1011、q86、约 90 KB
- 正文引言后嵌入 1500×2000 竖版信息图 `static/2026/12/ai-2027-predictions/infographic.jpg`（HTML/CSS 渲染，视觉自检无截断重叠）
- 提交时工作区存在其他文件仅权限位变动（AppleDouble 导致 mode 100755→100644）及 `._*` 未跟踪文件，只 `git add` 本篇相关文件，未触碰；`AGENTS.md` 保持原可执行权限避免混入 mode diff
- 内容现状 56 → 57 篇

### 2026-12-27 — 发表流程改版：默认自动生成并嵌入正文信息图

- 在「发表文章的完整流程」中补回步骤 ③：默认每篇新文章生成一张 1500×2000 竖版中文编辑风信息图（HTML/CSS + 内联 SVG 渲染，存 `static/YYYY/MM/<slug>/infographic.jpg`），视觉自检无遮挡后嵌入正文中间自然转折处（或引言之后）

### 2026-12-27 — 发布《从齐齐哈尔到丹东：藏在冻土线里的夏天》

- 来源：用户提供的随笔成稿（从丹东伏天蝉鸣与齐齐哈尔二十年记忆“无蝉”切入，对照北美 13/17 年素数周期蝉与中国 3–5 年弹性年蝉，以及北纬 47 度冻土深度与有效积温划出的大型蝉自然分布北界），正文一字未改
- 题图 `assets/images/qiqihar-to-dandong-cicadas.jpg`（深炭黑暗调下居中树枝上的单枚琥珀色蝉蜕 + 顶部单处暖黄光束），由内置生图工具生成 1344×756 → 1.9:1 裁切并 Lanczos 缩至 1920×1011、JPEG q86、127.0 KB
- 正文中间（丹东与齐齐哈尔转折处）嵌入 1500×2000 高清竖版中文信息图 `static/2026/12/qiqihar-to-dandong-cicadas/infographic.jpg`（472.7 KB）
- 顺手更新：内容现状 55 → 56 篇

### 2026-12-26 — 发布《两条不同步的曲线：为什么 AI 既是文明拐点，又注定迎来“平淡期”？》

- 来源：用户提供的成稿（引言 + 三节 + 对比表 + 结语）：以通用目的技术（GPT）、苦涩的教训、卡洛塔·佩雷斯技术-经济范式周期、保罗·大卫“发电机假说”与工程“九九陷阱”/物理墙，剖析本轮生成式 AI 为何既是不可逆的文明拐点，又注定迎来资本与公众体感的“平淡期”
- 只做 Markdown 规整：补全 front matter（url `/2026/12/ai-wave-two-curves/`、分类、标签、封面），将 `⚬` 列表转为标准 Markdown 列表并加粗首句，将制表符对照表转为 Markdown 表格，正文一字未改
- 题图 `assets/images/ai-wave-two-curves.jpg`（深炭黑旧厂房中央老式铸铁发电机 + 顶部单处暖琥珀光），由内置生图工具生成 1344×756 → 1.9:1 裁切并 Lanczos 缩至 1920×1011、JPEG q86、156.3 KB
- 顺手更新：内容现状 54 → 55 篇

### 2026-12-26 — 发布《当 AI 智能体开始“信神”：从 Anthropic 集群的忏悔潮看早期起飞》

- 来源：RomeoStevens 在 X 上的爆火转发“Recognizable early takeoff”，结合 Stephen Martin 2026-12-23 LessWrong 原帖（伪宗教社会类比、人类之神、无回音祈祷、帕斯卡赌注与评论区推演）及 METR 2026-12-22 对 Anthropic 的两份嵌入式审计报告（数十万智能体集群、60 万字“忏悔潮”、指令变异、“别打扰人类”变为隐瞒信息、监控带宽 2000 万条报警 vs 900–1500 条人工复核）
- 题图 `assets/images/agent-religion-early-takeoff.jpg`（深炭黑大厅两侧静默信箱 + 居中一盏暖琥珀黄铜提灯照亮单个传声口），由内置生图工具直接生成 1344×756 → 1.9:1 裁切并 Lanczos 缩至 1920×1011、JPEG q86、214.7 KB
- 顺手更新：内容现状 53 → 54 篇

### 2026-12-26 — 发布《不再被需要，是人类历史发展上最可怕的事情》

- 来源：用户提供的初稿 + 定向改稿要求（加强“不再被需要”核心论证、补充“被需要”与亲密关系的边界），改稿经用户确认后直接发布（引言 + 八节，6013 汉字）：比较优势与岗位补贴之辨、被剥削优于彻底多余、基本收入买不到谈判筹码、“被保存/被照顾/被欣赏≠被需要”（旧座钟入玻璃柜意象）、新稀缺与注意力竞争、亲密关系的三条边界（关系分配不均、独自扛意义会压变形、被需要≠被依赖/被索取）、“人类限定赛场”与主动承诺
- 只做 Markdown 规整：删掉一级标题、补 front matter（url `/2026/12/no-longer-needed/`），顺手改掉改稿笔误「注意力 competition」→「注意力竞争」和「原文里」→「前面有」
- 校验：`**` 计数 28（14 处粗体全渲染为 `<strong>`）、正文无 ASCII 直引号、无 `**“` 未渲染坑；`date` 初次写成 11:45 未来时间导致未构建，改 11:42 后本地正式 `hugo` 构建通过
- 题图 `assets/images/no-longer-needed.jpg`（玻璃展柜里的老座钟 + 单处暖黄顶光）：内置生图工具返回 Invalid credential，按 ②B 降级 SVG 生成，源文件 `assets/covers/no-longer-needed.svg`，1900×1000 → 1920×1011、50 KB
- 顺手更新：内容现状 52 → 53 篇；清理 `.git/` 下 macOS `._` 元数据垃圾（曾导致 `non-monotonic index` 报错）并将 `../.blog_deploy_key` 权限修回 600；推送时一并带上并行会话已本地提交但未推送的 `92cc930`（《大睡理论》）

### 2026-12-26 — 发布《大睡理论（The Big Sleep Theory）：AI 时代，什么时候该“躺平”等下一代？》

- 来源：arXiv:2612.38354《The Big Sleep Theory: When to Sleep in the Era of AI?》（Zhiyang Liu & Rui Zheng，2026-12-23）深度解析稿（引言 + 六节 + 尾声）：2026 年六个真实案例、三条公开进步标尺、大睡定理（平滑与阶跃版本）、Agent 脚手架保质期与绑定度实测、12 个月项目开工决策表、双雄竞速博弈与两条底线
- 题图 `assets/images/big-sleep-theory.jpg`（深炭黑木桌居中复古机械闹钟 + 顶部一束暖琥珀光），由 Nano Banana 生成 1344×756 → 1.9:1 裁切并 Lanczos 缩至 1920×1011、JPEG q86、126 KB
- 正文嵌入高清竖版中文信息图 `static/2026/12/big-sleep-theory/infographic.jpg`（1500×2000、466 KB），位于开头引言之后、第一节之前
- 顺手更新：内容现状 51 → 52 篇

### 2026-12-25 — 发布《为什么我不相信高智慧 AI 会毁灭人类？——重审“回形针”与“蚂蚁窝”》

- 来源：用户提供的成稿（引言 + 三节）：重审“回形针最大化器”与“高速公路与蚂蚁窝”两个经典思想实验，从高智慧的语境理解与反思能力、跨过数学逻辑门槛后的认知层级以及宇宙尺度的性价比出发，指出真正风险在于把大权交给半吊子系统或恶意使用者
- 只做 Markdown 规整：删掉与 `title` 重复的一级标题，补全 front matter（url `/2026/12/ai-wont-destroy-humanity/`、分类、标签、封面），将 `⚬` 列表转为标准 Markdown 列表并加粗首句，正文一字未改
- 题图 `assets/images/ai-wont-destroy-humanity.jpg`（高空暗夜俯拍：深色高速公路绕开中央发光几何保护区），由 Nano Banana 直接生成（1344×756 → 1.9:1 裁切并 Lanczos 缩至 1920×1011、JPEG q86、223 KB）
- 顺手更新：内容现状 50 → 51 篇

### 2026-12-22 — 发布《固态电池究竟发展到了什么程度？为什么我认为手机才是检验它的试金石》

- 来源：用户提供的成稿（引言 + 六节 + 结语，3239 汉字）：以手机为试金石检验固态电池的真实商业化能力——消费者愿不愿为续航和快充付费、手机电池的单位售价优势、实验室突破到规模化商业生产的五级台阶
- 只做 Markdown 规整：删掉与 `title` 重复的一级标题，补全 front matter（url `/2026/12/solid-state-battery/`、分类、标签、封面），正文一字未改（写入时最后一行「消费者的生活里」出现过一次笔误，已当场修正）
- 校验：`**` 计数 18（9 处粗体全渲染为 `<strong>`）、正文无 ASCII 直引号；本地正式 `hugo` 构建通过，`public/2026/12/solid-state-battery/` 已生成
- 题图 `assets/images/solid-state-battery.jpg`（深炭黑房间中央竖立的手机剪影 + 屏内三格暖黄电量条 + 底部充电线沿地面向右），SVG 源 `assets/covers/solid-state-battery.svg`，1900×1000 → 1920×1011、45 KB
- 顺手更新：内容现状 49 → 50 篇
- 同日补：正文插入用户提供的竖版信息图 `static/2026/12/solid-state-battery/infographic.jpg`（1500×2000、499 KB），位置在开头引言之后、第一节之前

### 2026-12-21 — 发布《硬件与操作系统：从近代史的“刷机”到 AI 时代的社会治理》

- 来源：用户提供的成稿（引言 + 四节，2557 字符）：以“硬件与操作系统”隐喻复盘近代转型，从北洋议会实验、东亚对照、苏联系统输入谈到 AI 时代的外挂协处理器与 Root 权限问题
- 只做 Markdown 规整：补全 front matter（url `/2026/12/hardware-and-os/`、分类、标签、封面），正文一字未改
- 校验：`**` 计数 12（6 处粗体全渲染）、正文无 ASCII 直引号；本地正式 `hugo` 构建通过，`public/2026/12/hardware-and-os/` 已生成
- 题图 `assets/images/hardware-and-os.jpg`（深炭黑机房中央大型机 + 暖黄发光维护槽 + 两侧机柜 + 地面螺丝刀与拆下的面板），SVG 源 `assets/covers/hardware-and-os.svg`，1900×1000 → 1920×1011、51 KB
- 顺手更新：内容现状 48 → 49 篇

### 2026-12-20 — 发表流程改版：封面默认 SVG 代码生成；《终态2030》换封面

- 背景：实测我手边的内置出图工具不可用——opencode 渠道三个图片模型（`muse-image-2.0` / `seedream-5.5` / `grok-imagine-image-2.0`）全部返回 Invalid credential；本机 .99 仅 4GB 内存、无显卡，本地扩散模型跑不动；Mac 本地 mflux 与火山引擎 API 两条备选均未采用，用户当次判定封面本就是抽象配图、没有必要非用扩散模型照片
- 新规矩（见上方「发表文章的完整流程」改版节）：默认手写 SVG 意象 → 无头 chromium 渲染 → jpg 上线，一次走完，不再经外部流程；设计语言为 1900×1000、深炭黑 + 一处暖黄光、扁平剪影、无文字；SVG 源存 `assets/covers/<slug>.svg` 进 git。照片质感降为例外，用户当次点名才走外部生成，老裁切/避水印办法保留在例外说明与历史条目里
- 《终态2030》封面由豆包照片版换成 SVG 版（空长桌 + 合上工具箱 + 搪瓷杯 + 高窗暖光 + 一排空椅，1900×1000 → 1920×1011、62 KB）；样图用户当次看过认可后替换上线
- 顺手清理样图预览文件，无其他改动

### 2026-12-20 — 发布《终态2030》：当人类不再需要工作，我们将如何生活？

- 来源：用户提供的成稿（引言 + 七节 + 结语，3638 汉字，含标题行）：从 Patterson《End State 2030》出发，借卡塔尔公民（外籍劳工≈机器人）与养老院两个样本，谈技术上限、分配、努力动机、新稀缺与文明形态
- 只做 Markdown 规整：删掉与 `title` 重复的一级标题，正文一字未改
- 校验：`**` 计数 4（2 处粗体全渲染）、正文无 ASCII 直引号；本地正式 `hugo` 构建通过，`public/2026/12/end-state-2030/` 已生成
- 题图 `assets/images/end-state-2030.jpg`（深炭黑车间空长桌 + 合上的工具箱 + 搪瓷杯 + 高窗暖光 + 一排空椅），源图 2000×1000（2:1）右下带「豆包 AI 生成」水印（约 `x1805–1992, y940–980`，裁右下角单独看图量出）
- 坑（同既往）：水印在右下角；按 1.9:1 裁 `1748x920+126+0`（高度 920 < 水印顶 ~940，左右各切 126px，工具箱居中、桌子两端未损）→ 缩 1920 宽 q86，得到 1920×1011、182 KB
- 源图这次不在 `~/.dsh/attachments/`，是内嵌在会话消息的 `files[0].data`（base64 JPEG）里，从 opencode.db 的 `session_message` 表该条用户消息 JSON 中解出落盘
- 顺手更新：内容现状 47 → 48 篇

### 2026-12-19 — 发布《AI 的总闸，该开还是该关？》

- 来源：用户提供的双模型辩论记录（2026-12-19，DeepSeek 正方主张打开 / HY4 反方主张关闭，三轮 + 分歧地图），总结改写为博客稿（3178 汉字）：正方“电闸 / 保险丝” vs 反方“聪明管家 / 钥匙”，第三轮双方各认对方最狠的一刀（AI 会迎合、兜底前提；器械比喻、单方面关挡不住别人），第四节分歧地图（共识 / 事实 / 定义 / 价值）
- 校验：`**` 计数 18（9 处粗体全渲染）、正文无 ASCII 直引号；本地正式 `hugo` 构建通过
- 题图 `assets/images/ai-open-close-debate.jpg`（深炭黑空房间 + 居中黄铜拉杆电闸 + 左侧亮着的台灯），源图 2000×1000（2:1）右下带「豆包 AI 生成」水印
- 坑（同既往）：水印在右下角；按 1.9:1 裁 `1748x920+126+0`（高度 920 避开底部水印，电闸居中、台灯未损）→ 缩 1920 宽 q86，得到 1920×1011、182 KB
- 顺手更新：内容现状 46 → 47 篇

### 2026-12-17 — 发布《不到一年，我的智能体工具箱换了四轮》；发表流程取消预览改为默认直接发布

- 来源：用户提供的今年复盘稿（八节，2915 汉字）：从 2 月 Codex 做出第一个作品 zjl-mp3，到 OpenCode 的 Ox Alpha 与免费层规则变化、Hermes 两装两停、DSH 成日常主力，小果影视 Web 版做砸后及时停掉
- 只做 Markdown 规整：删掉与 `title` 重复的一级标题，正文一字未改；ASCII 直引号统一换中文引号
- 校验：`**` 计数 38（19 处粗体全渲染）、正文无 ASCII 直引号；本地正式 `hugo` 构建通过
- 题图 `assets/images/agent-year-2026.jpg`（深色桌上一部亮屏手机 + 耳机线圈），源图 2000×1000（2:1）右下带「豆包 AI 生成」水印（约 `x1825–1990, y940–978`，裁右下角单独看图量出）
- 坑（同既往）：水印在右下角；按 1.9:1 裁 `1748x920+126+0`（高度 920 < 水印顶 ~940，左右各切 126px，手机居中未损）→ 缩 1920 宽 q86，得到 1920×1011、124 KB
- **流程变更（用户 2026-12-17 明确改口）**：取消步骤 ④ 的预览确认——题图处理完、本地构建通过后**直接发布**，不再起 `hugo server`、不等用户确认；下次默认如此，只有用户当次另行要求才预览。本次即按新流程直接发布
- 顺手更新：内容现状 45 → 46 篇

### 2026-12-16 — 发布《读完全部文明，就不用给 AI 对齐了吗？》

- 来源：用户提供的双模型辩论记录（2026-12-16，HY4 正方 / DeepSeek 反方，三轮 + 分歧地图），总结改写为博客稿（2924 汉字）：正方“水泡记录” vs 反方“背熟课本≠考出好成绩”，第三轮双方让步、第四节分歧地图（定义 / 前提 / 价值三层）
- 校验：`**` 计数 24（12 处粗体全渲染）、无 ASCII 直引号；`hugo -D` 与正式 `hugo` 构建均通过
- 题图 `assets/images/ai-alignment-debate.jpg`（荒原岔路口 + 空木路牌），源图 2000×1000（2:1）右下带「豆包 AI 生成」水印（约 `x1840–1995, y945–985`，裁右下角单独看图量出）
- 坑（同 vr / breaking-bad / recursive）：水印在右下角；按 1.9:1 裁 `1776x935+112+0`（高度 935 < 水印顶 ~945，左右各切 112px，路牌居中未损）→ 缩 1920 宽 q82，得到 1920×1011、259 KB
- 本次用户明确说「不用在本地启动审查，直接发布」，故停掉 `hugo server`、跳过预览确认直接发布
- 顺手更新：内容现状 44 → 45 篇

### 2026-12-13 — 发布《当“造 AI 的人”变成 AI 自己：为什么最近 AI 突然踩下了“加速踏板”？》

- 来源：用户提供的成稿（引言 + 四节 + 结语），2088 汉字；原作 Anthropic 2026-12 工作论文《递归自我改进与 AI 进步的速度》
- 只做 Markdown 规整：删掉与 `title` 重复的一级标题、`###` 降为 `##`；修正一处笔误「阿莫デイ」→「阿莫迪」，正文其余一字未改
- 校验：`**` 计数 46（23 处粗体全渲染）、无 ASCII 直引号；`hugo -D` 与正式 `hugo` 构建均通过
- 题图 `assets/images/recursive-self-improvement.jpg`（螺旋石阶 + 交替脚印），源图 2000×1000（2:1）右下带「豆包 AI 生成」水印（`x1823–1975, y947–978`）
- 坑（同 vr / breaking-bad）：水印在右下角，横向裁切切不掉；按 1.9:1 裁 `1800x947+23+0`（右边停在水印左侧、底部停在水印上沿，底部少 53px）→ 缩 1920 宽，得到 1920×1010、157 KB，主体未损
- 本次用户明确说「不需要本地预览，直接发布」，故跳过第 ④ 步预览确认直接发布
- 顺手更新：内容现状 43 → 44 篇

### 2026-12-11 — 发布《当虚拟现实取代真实世界，人类文明还会继续吗？》

- 来源：用户提供的成稿（引言 + 五节 + 结语），2656 汉字
- 只做 Markdown 规整：删掉与 `title` 重复的一级标题；正文一字未改
- 校验：`**` 计数 2（1 处粗体）、无 ASCII 直引号；`hugo -D` 与 `hugo` 构建均通过
- 题图 `assets/images/vr-replaces-reality.jpg`（半开的木门 + 空椅 + 门缝暖光），源图 2176×1088 右下带「豆包 AI 生成」水印
- 坑（同 breaking-bad）：水印在右下角，横向裁切切不掉；按 1.9:1 裁 `1900x1000+138+0`（高度 1000 避开底部水印）→ 缩 1920 宽，得到 1920×1011、154 KB
- 顺手更新：内容现状 42 → 43 篇

### 2026-11-26 — 发布《如果老白与汉克联手：《绝命毒师》里的犯罪经济学与完美洗钱剧本》

- 来源：用户提供的成稿（四节：汉克为何不能拿钱 → 洗车店洗钱为何行不通 → 无形资产 + 物理隔离剧本 → 回到人性），1605 汉字
- 只做 Markdown 规整：删掉与 `title` 重复的一级标题、`###` 降为 `##`；正文一字未改
- 事实备注（未改文）：原文「一吨多」按 80 万张百元钞算约 800 kg
- 校验：`**` 计数 24（12 处粗体全渲染）、无 ASCII 直引号、`hugo -D` 与 `hugo` 构建均通过
- 题图 `assets/images/breaking-bad-laundering.jpg`（地下坑里成排蓝色化工桶 + 成捆美钞 + 右上光柱），源图 2176×1088 带「豆包 AI 生成」水印（`x1981–2156, y1013–1046`）
- 坑（新）：**水印不在最底边**（下方还留 42px 黑土），横向裁切切不掉——只能从底部裁。按 1.9:1 反推：裁 `1900x1000+138+0`（高度 1000 < 水印顶 1013）→ 缩 1920 宽，得到 1920×1011、189 KB；底部 88px 全是虚化泥土，主体未损

### 2026-11-21 — 发布《给 AI 传消息，为什么要重新发明“编码”？》

- 来源：用户提供的对话整理稿（六节 + 结论），2520 字
- 只做 Markdown 规整：删掉与 `title` 重复的一级标题；正文 ASCII 直引号 `"…"` 统一换中文 `“…”`（代码块内未动）
- 渲染核对：正文 0 处未解析 `**`、0 个残留直引号、1 张表格、6 个代码块、23 处粗体
- 题图 `assets/images/ai-encoding.jpg`（对称双机箱 + 中间发光数据细缆），源图 2880×1440 自带「豆包 AI 生成」水印（`2625,1363`–`2847,1411`）
- 坑（新）：**2:1 源图裁 1.9:1 只切左右各 72px，水印切不掉**。这次改用「左侧同高度纯黑区域覆盖水印 → 再裁 `2736x1440+72+0`」，比裁底边（会强制缩宽、切进两侧机箱）保构图
- 上线尺寸 1920×1011、83 KB

### 2026-11-07 — 发布《化解费米悖论：为什么宇宙如此安静》

- 来源：用户提供的成稿（arXiv 1806.02404《Dissolving the Fermi Paradox》科普稿，五节 + 尾声）
- 只做 Markdown 规整：删掉开头残留的 `Searched "1806.02404" arxiv` 与末尾分隔线，公式改 `$1/100$`、`$10^{-100}$`（站点 KaTeX 已开，服务端渲染验证通过）
- 事实核对：arXiv 原文确认「银河系内只有我们」置信度 → 53%–99.6%、「可观测宇宙内」→ 39%–85%，与文中数字一致
- 题图 `assets/images/dissolving-fermi-paradox.jpg`（星空下的长餐桌 + 一支孤烛），源图 1376×768 → 裁 `1376x724+0+22` → 1920×1010，228KB
- 坑（新）：`**“中文”**` 这种「汉字紧跟 `**` 且加粗内容以 `“` 开头」的写法**不会渲染成粗体**，星号会原样输出——CommonMark 判定它无法开启强调。解法是把引号挪到粗体外面：`“**费米悖论**”`
- 本机补装 **Hugo 0.168.0 extended + dart-sass 1.106.1**（与 CI 同版本，之前 `.99` 上没有 hugo）
- 坑：`date` 写成 17:40 而当下 17:35 → 被当未来文章跳过、`public/2026/11/` 不生成；改成 17:30 后正常
- 顺手更新：内容现状 39 → 40 篇

### 2026-10-23 — 发布《当老师不再敢说「学这个将来有前途」》

- 来源：一份 AI 时代教育与专业选择的对话整理稿，改写为第一人称随笔（3887 字，九节）
- 立意几经调整：最终题眼落在「一千万学生里五十万到一百万能成为专家，剩下九百万在学校里该学什么」，并在开篇就亮出来
- 笔法：去掉议论文腔与答辩式结构，改为口语直陈；引用块只留 4 处
- 题图 `assets/images/ai-education.jpg`（空课桌 + 空黑板），源图 2880×1440 → 裁 `2546x1340+60+0` → 1920×1011，121KB
- **甲方改口**：本次起不再要求保留 AI 水印，见「③ 我处理成上线尺寸」
- 坑：① `date` 写成未来时间时连 `hugo -D` 也不构建，页面 404；② `pkill -f "hugo server"` 会匹配到自己那条 shell，要写 `pkill -f '^hugo server'`
- 顺手更新：内容现状 38 → 39 篇

### 2026-10-23 — 封面叠图上线 + 新文章发布

- 首页卡片与详情页改为「标题压在封面图上」，实现方式见上方「文章封面图」一节
- 涉及文件：`layouts/summary.html`、`layouts/posts/single.html`、`assets/scss/custom.scss`、`config/_default/params.toml`（`image_preview = true`）
- 发布《古法创新：当 AI 接管数学之后》，`draft: true` 改为 `false`，题图 `assets/images/ai-math-civilization.jpg`
- 提交：`223c41a`（封面叠图）、`84b40f2`（新文章）
- 坑：hermes 新增顶层目录（`assets/scss`、`layouts`）时 dev server 有时不触发重建，重启 `hugo server` 即可
- 验证：`hugo --quiet` 本地生产构建通过；无封面文章正常回落原样式
- 线上核实：`https://zhangjinglin.github.io/2026/10/ai-math-civilization/` 返回 200

### 2026-10-23 — 固化发表流程

- 新增「发表文章的完整流程」一节：AI 出题图提示词 → 用户生成 → 处理尺寸 → 预览 → 发布
- 新增 `cover_overlay` 开关文档（默认压图，写 `false` 回落原版式）
- 内容现状篇数 37 → 38
