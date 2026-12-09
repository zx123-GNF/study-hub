# 工科课程复习中心

期末复习用的静态站点集合：章节学习、在线测试、模拟考试、错题本、速记专区、7 天复习计划。
全部为**单文件、零外部依赖**页面，不加载任何第三方脚本、字体或 CDN，弱网下一次即可打开。

## 在线地址

- 课程中心：https://zx123-gnf.github.io/study-hub/
- 另一个站点（模电 · 电路 · 数电 · 复变 · 概率 · 高数上下）：https://zx123-gnf.github.io/analog-handbook/courses/

## 目录结构

| 路径 | 课程 | 章节 | 题库 |
|---|---|---|---|
| `/linear-algebra/` | 线性代数 | 7 | 219 |
| `/engineering-mechanics/` | 工程力学 | 7 | 200 |
| `/engineering-quota/` | 工程定额 | 7 | 194 |
| `/drone/` | 无人机 | 7 | 203 |

共 4 门课程、28 章、816 道题。每门课顶部导航都能跳回课程中心。

## 内容来源与更新

源文件在 `E:\学习网站\<课程名>\<课程名>.html`，重新发布：

```bash
node tools/extract_meta.js tools/meta_new.json 线性代数 工程力学 工程定额 无人机
node tools/build_hub_new.js
node tools/sync_new_site.js
git add -A && git commit -m "update" && git push
```

说明：公共模板 `E:\学习网站\_framework\template.html` 里的「课程中心」入口指向 `../courses/`（服务于另一个站点），
本仓库的课程页由 `sync_new_site.js` 在同步时改为 `../`，所以两边可以共用同一套模板与生成器。

## 关于国内访问速度

GitHub Pages 在国内实测 0.6–1.5 秒可打开；Cloudflare Pages 免费版会被路由到洛杉矶，国内访问不稳定。
