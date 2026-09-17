
# json-to-code — 项目约定（给 AI 协作时参考）

纯前端、单文件的 JSON 转代码工具。面向人类的说明见 `README.md`；本文件记录**改代码时必须知道的红线与约定**。项目与同级目录 `../json-viewer`、`../xml-viewer` 保持同一套设计与代码风格。

## 红线（不要破坏）

- **单文件、零构建、零依赖**：全部 HTML / CSS / JS 都在 `index.html` 一个文件里。**禁止**引入打包器（Vite/Webpack 等）、框架（React/Vue 等）、npm 依赖或构建步骤。新增能力用原生 JS 实现。
- **纯前端、无后端**：所有解析、类型推断与代码生成均在浏览器本地完成，不上传任何数据。
- 主题用根元素 `html.dark` 类切换，配色全部走 `:root` / `html.dark` 里的 CSS 变量。新增颜色请复用已有变量，不要硬编码。`localStorage` key 固定为 `j2c-theme`。
- `favicon.svg` 为独立文件，使用蓝紫渐变（`#2563eb` → `#7c3aed`）圆角方块 + 白色 `{}>` 标志。

## 文件结构

- `index.html` — 全部代码（结构 + 样式 + 脚本）。
- `favicon.svg` — 站点图标。
- `.github/workflows/deploy.yml` — GitHub Pages 部署：仓库根即站点根，push 到 `main` 自动部署。
- `README.md` — 面向用户的功能说明与在线访问地址。
- `CLAUDE.md` — 本文件，记录协作约定。

## UI 约定

- **按钮文案保持极简**：每个按钮都带 SVG 图标，图标已承担表意，文字尽量短（如「导入」「粘贴」「示例」「复制代码」「下载」）。
- 工具栏按钮（导入 / 粘贴 / 示例 / 复制代码 / 下载）+「选择语言」弹框入口；弹框提供 TypeScript、Go、Python、Java、Kotlin、Swift、C#、Rust、PHP、Dart、Objective-C、C++。
- 页头右侧两个图标按钮：GitHub 源码链接（仓库 `https://github.com/wangruofeng/json-to-code`，新标签页打开）、深浅色主题切换。
- 主体为左右分栏：左侧 JSON 输入（高亮叠层 + 格式化），右侧生成代码（只读 `pre`）。
- 统计区固定格式：`N 个类型 · M 行代码`。

## 解析与生成约定

- JSON 解析失败时，按 json-viewer 风格展示错误框，并定位到具体行列与字符偏移。
- 类型推断：递归合并；数组元素取联合类型；对象数组合并为单一类型（键取并集，缺失键标记可选）；全整数样本映射为整数类型。
- TypeScript 输出 `interface`，可选字段加 `?`，联合类型用 `\|`；Go 输出 `struct + json tag`，缺失键加 `omitempty`；Python 输出 `@dataclass`，字段转 `snake_case`，缺失键默认 `None`。其余语言输出各自常见的 class/struct 类型定义。
- 代码着色仅分关键字 / 类型 / 标识符三色，必须使用 `createElement` 渲染，禁止 `innerHTML` 注入生成后的代码。

## 在线地址

已部署到 GitHub Pages：https://blog.wangruofeng007.com/json-to-code/
