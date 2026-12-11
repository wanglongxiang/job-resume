# job-resume

求职用个人简历，纯静态单页站点（HTML / CSS / JS），已发布到 GitHub Pages。

- 站点地址：https://wanglongxiang.github.io/job-resume/
- 仓库地址：https://github.com/wanglongxiang/job-resume

## 文件结构

```
index.html      简历正文（唯一需要改内容的文件）
css/style.css   屏幕版式 + 打印版式（@page A4）
js/main.js      打印按钮，仅调用 window.print()
.nojekyll       跳过 GitHub Pages 的 Jekyll 处理
```

无构建工具，双击 index.html 即可预览，也可用任意静态服务器：

```bash
python -m http.server 8080
```

## 一、替换占位内容

全文搜索「待补充」，逐条替换。当前占位位置：

| 位置 | 占位内容 |
| --- | --- |
| 页面标题 `<title>` | 个人简历 · 待补充 |
| 姓名 | 待补充 |
| 求职意向 | 待补充（建议填后端开发 / 游戏服务端开发） |
| 期望城市 | 待补充 |
| 工作年限 | 待补充 |
| 手机 / 邮箱 | 待补充 |
| 工作经历：公司名称 | 待补充（公司名称） |
| 工作经历：任职时间 | 任职时间待补充 |
| 工作经历：系统名称与负责模块 | 正文括号内 |
| 工作经历：量化结果 | 正文括号内 |
| 项目经历：项目时间 | 项目时间待补充 |
| 项目经历：Redis 使用场景 | 正文括号内 |
| 项目经历：备份周期与恢复演练 | 正文括号内 |
| 项目经历：Playwright 用例数量 | 正文括号内 |
| 项目经历：在线人数 / 留存 / 性能 | 正文括号内 |
| 项目经历：《山河九渡》仓库地址 | 正文「其他」章节 |
| 教育背景：学校 / 专业 / 学历 / 时间 | 待补充 |
| 其他：文档类型与使用方 | 正文括号内 |
| 其他：证书 / 博客 | 待补充 |
| 专业技能：MySQL 数据规模、K8s 具体场景 | 正文括号内 |
| 专业技能：PHP 框架与项目范围 | 正文括号内 |

替换建议：

1. 只写事实，量化数字没有就删掉括号而不是编造，例如「接口数量待补充」可直接删除该分句。
2. 求职侧重调整顺序：投后端开发，把「专业技能」的 Go / MySQL / Redis / Docker 放前面；投游戏服务端，把项目经历提到工作经历之前。
3. 改完后全文再搜一次「待补充」，确认数量为 0。

## 二、打印或导出 PDF

浏览器直接打印即可，页面已按 A4 做了分页控制。

1. 打开站点，点右上角「打印 / 导出 PDF」，或按 `Ctrl + P`。
2. 目标打印机选「另存为 PDF」。
3. 纸张 A4，缩放 100%，边距「默认」，勾选「背景图形」（页眉横线与浅色边框需要）。
4. 取消页眉页脚，导出后检查页数是否在一到两页。

版式约束：正文字号 9.5pt，页边距 12mm / 14mm，章节和列表项设置了 `break-inside: avoid`，标题不会被切到上一页末尾，条目也不会断在跨页处。内容增多到两页以上时，优先删减括号内的补充说明，而不是缩小字体。

## 三、GitHub Pages 部署

仓库为 public，Pages 指向 `main` 分支根目录（/）。

发布方式任选其一：

- 网页操作：仓库 Settings → Pages → Build and deployment → Source 选 `Deploy from a branch`，Branch 选 `main`，目录选 `/ (root)`，保存。
- 命令行（需有 pages 权限的 token）：

```bash
gh api -X POST repos/wanglongxiang/job-resume/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
```

更新内容后只需：

```bash
git add -A
git commit -m "update resume"
git push
```

Pages 一般在 1 分钟内重新构建完成，可用下面的命令查看状态：

```bash
gh api repos/wanglongxiang/job-resume/pages --jq '.status'
gh api repos/wanglongxiang/job-resume/pages/builds/latest --jq '.status'
```

## 四、说明

- 仓库仅存放简历静态页面，不含任何构建产物与依赖。
- 页面不加载外部字体与第三方脚本，打印和离线打开都不依赖网络。
