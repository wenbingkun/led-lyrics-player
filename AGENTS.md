# AGENTS.md

本文件是本仓库给 AI 编码代理的唯一项目说明。用户以中文沟通，代码、命令、标识符保持英文。

## 项目

面向舞台演出的 LED 风格歌词显示器：纯 HTML/CSS/JS（ES Modules），无构建步骤；另有 Tauri 打包的 Windows 桌面版。

| 路径 | 作用 |
|---|---|
| `index.html` | 入口与 UI 布局 |
| `js/player.js` | `LEDLyricsPlayer` 类（约 3300 行），状态、播放、UI、快捷键的中心控制器 |
| `js/app.js` | 启动器，`DOMContentLoaded` 时实例化 `LEDLyricsPlayer` |
| `js/config.js` | 运行时常量（`DEBUG`、`THROTTLE`、字号、`LRC.APPLY_OFFSET`） |
| `js/utils.js` | 日志与文本工具函数 |
| `css/style.css` | 样式；主题用 CSS 变量定义（classic、gold、blue、rainbow） |
| `tests/` | Node 原生 `assert` + 自定义 runner |
| `src-tauri/` | Tauri 桌面壳（`frontendDist` 指向 `../app`） |
| `wrangler.jsonc` | Cloudflare 静态资源部署，`assets.directory` 为仓库根 |
| `.github/workflows/tauri-windows.yml` | 手动触发（输入 `version`）的 Windows 构建与发布 |

`local_media/`、`app/`、`lyrics/`、`mp3/` 等在 `.gitignore` 中，不要提交媒体文件。

## 常用命令

```bash
node --experimental-vm-modules tests/run-tests.mjs   # 必须带这个 flag，否则 vm.SourceTextModule 不存在
python3 -m http.server 8000                           # 本地预览；也可直接用 Chromium 打开 index.html
```

Tauri 构建只在 GitHub Actions 里做：workflow 把 `index.html`、`css/`、`js/` 复制到 `app/`，再用 `tauri-action` 打包并发布 `v<version>`。

## 架构要点

- 状态存在 `LEDLyricsPlayer` 实例属性上（`songs[]`、`currentSongIndex`、`isPlaying` 等）。
- 歌词同步用 `requestAnimationFrame` 循环。
- 设置（主题、字号、播放速度）持久化到 `localStorage`。
- 音频元素按需创建（`ensureAudioElement()`）；资源清理靠 `objectUrls` Set 和 `eventListenerRegistry` Map 追踪，新增 object URL / 事件监听时要登记。
- LRC：`parseLrc()` 解析时间戳；音频与歌词按文件名做模糊匹配（Levenshtein 距离）。
- 文件夹选择依赖 Chromium API，其他浏览器有限制。

## 测试

- `tests/utils.test.mjs`：工具函数；`tests/player.core.test.mjs`：LRC 解析、时间计算；`tests/player.ui.test.mjs`：DOM 与 UI 渲染；`tests/test-helpers.mjs`：DOM / Audio / FileReader mock。
- 新用例写成 `await test('name', async () => { ... })`，保持小而确定。
- 改 `js/` 后至少跑一遍测试；UI 改动另外在浏览器里手动验证。

## 约定

- 4 空格缩进，ES Modules（`import`/`export`），命名描述性强（如 `updateLyricsDisplay`）。
- DOM id / class 与 `index.html`、`css/style.css` 保持一致。
- 生产代码不引入外部依赖。
- 提交信息：历史上是简短的英文祈使句（如 "Redesign control panel with tab navigation"），沿用即可。
- 协作流程：方案、实现、审核、合并和发布动态分配，任何 AI 代理均可接手；同一工作区同一时间只允许一个代理写入，默认在主工作区操作，仅在真并行写入、主工作区不可打断或用户明确要求时使用独立 `git worktree`（用完清理）。中高风险改动在 commit/push 前须经独立只读会话审核通过（`APPROVE`），低风险明确改动跑完测试即可；合并须经用户当次明确授权。
- 私有临时材料放 `.local/`（不纳入 Git），不写入本文件。
