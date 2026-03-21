# Telus Blog

![Node.js >= 20](https://img.shields.io/badge/node.js-%3E%3D20-brightgreen)
![pnpm >= 9](https://img.shields.io/badge/pnpm-%3E%3D9-blue)

一个基于 Astro 构建的个人博客项目，用于记录学习笔记、算法训练、项目实践和技术思考。

## 链接

- GitHub: https://github.com/zgq1008
- Blog Repo: https://github.com/zgq1008/zgq1008.github.io
- LeetCode: https://leetcode.com/u/zgq1008

## 特性

- 基于 Astro + Tailwind CSS
- 流畅的页面切换动画
- 明暗主题切换
- 可配置主题色与首页 Banner
- 响应式布局
- Pagefind 本地搜索
- Markdown 扩展语法支持
- 目录（TOC）与 RSS

## 本地开发

1. 安装依赖

```sh
pnpm install
```

2. 启动开发环境

```sh
pnpm dev
```

3. 浏览器访问

```text
http://localhost:4321
```

## 常用命令

| Command                    | Action                                           |
|:---------------------------|:-------------------------------------------------|
| `pnpm install`             | 安装依赖                                         |
| `pnpm dev`                 | 启动本地开发服务                                 |
| `pnpm build`               | 构建生产产物到 `dist/`                           |
| `pnpm preview`             | 本地预览生产构建                                 |
| `pnpm check`               | 运行检查                                         |
| `pnpm format`              | 使用 Biome 格式化代码                            |
| `pnpm new-post <filename>` | 创建新文章                                       |
| `pnpm astro ...`           | 执行 Astro CLI 命令                              |

## 文章 Frontmatter 示例

```yaml
---
title: 我的第一篇文章
published: 2026-03-21
description: 这里是文章摘要。
tags: [Markdown, 学习]
category: 笔记
draft: false
---
```

## 目录结构说明

- `src/content/posts/`：博客文章
- `src/content/spec/about.md`：About 页面内容
- `src/config.ts`：站点标题、导航、个人信息等配置
- `astro.config.mjs`：站点地址、构建与集成配置

## 部署

可部署到 GitHub Pages、Vercel、Netlify 等平台。

部署前请确认：

1. 已在 `astro.config.mjs` 中设置正确的 `site`
2. 已在 `src/config.ts` 中配置个人链接信息

## 许可证

本项目遵循 MIT License。
