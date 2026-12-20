# WordPress 后台管理助手（weiruan-wordpress）

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-wordpress)](https://github.com/weiruankeji2025/weiruan-wordpress/stargazers) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![官网](https://img.shields.io/badge/%E5%AE%98%E7%BD%91-weiruan.org-blue.svg)](https://weiruan.org)

WordPress 后台管理油猴插件：在任意页面都能快速发文、看统计、管理你的 WordPress 站点，不用进后台。

## 功能亮点

- **文章发布**：可视化富文本编辑器（粗体/斜体/下划线/列表/标题/引用、插入链接和图片），选分类和标签，支持立即发布 / 草稿 / 待审核，可快速查看最近文章
- **访客统计**：今日/本周/本月/总访问量、文章数与评论数、热门文章排行；支持 WP Statistics（推荐）、Jetpack Stats、Koko Analytics、Post Views Counter，一键刷新
- **网站设置**：站点信息显示、深色/浅色主题切换、仪表盘/文章/评论/用户/主题/插件快捷链接
- **更多功能**：文章列表管理（查看/编辑/删除）、最新评论、查看网站等快捷操作
- **技术说明**：走 WordPress REST API + 应用程序密码 Basic Auth，`GM_xmlhttpRequest` 跨域，自动检测 `/wp-json` 或 `?rest_route=` 端点格式，配置持久化存储
- 当前版本 v1.3.0：重构 UI、新增访客统计与多统计插件支持

## 安装 / 使用

1. 安装 [Tampermonkey](https://www.tampermonkey.net/)（或 Greasemonkey）
2. 新建脚本，粘贴 `wordpress-admin-panel.user.js` 全部代码并保存；或直接在浏览器打开该文件点「安装」
3. 在任意页面点右下角蓝色 WordPress 图标打开面板，点右上角配置按钮，填入站点地址、管理员用户名、**应用程序密码**
4. 应用程序密码在 WordPress 后台「用户 → 个人资料 → 应用程序密码」生成（只显示一次，立即复制保存）；注意它不是登录密码
5. 「发布」标签写文章、「统计」标签看数据、「设置」标签跳后台快捷链接；Tampermonkey 菜单也可快速直达

### 注意事项

- 必须用应用程序密码，用户角色需为管理员或编辑；WordPress 需 5.6+ 才支持应用程序密码
- 访客统计需先装统计插件（如 WP Statistics），否则显示「--」
- 建议在 HTTPS 站点上使用；报「不能为此用户创建文章」多为密码用错或权限不足

## 相关项目

- [威软科技工具集](https://weiruan.org/index.php/tools/) — 更多威软开源工具
- [威软视频下载站主题](https://github.com/weiruankeji2025/weiruan-wordpress-Video-site-theme) — WordPress 视频下载站主题
- [威软去广告](https://github.com/weiruankeji2025/weiruan-ads) — 智能视频广告拦截：油猴 + Chrome 插件

## License

[MIT](LICENSE) © 2026 weiruankeji2025
