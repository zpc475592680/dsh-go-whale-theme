# DSH Go 鲸鱼版 · 配套素材

DSH Go 手机 App 的「黑白鲸鱼」美化配套，都是我自己做的，随时可取。

## 目录

| 路径 | 内容 | 用法 |
|---|---|---|
| `theme/su-bai-theme.zip` | 素白主题包（白底、无边框、字号 0.85） | `设置 › 主题 › 主题包与创意工坊 › 导入`，下载后改名为 `素白-主题包.zip` |
| `splash/whale-splash-white.mp4` | 开机动画（鲸鱼黑幕 → 白底欢迎，5.4 秒） | `设置 › 主题 › 启动画面 › 自定义`，适配方式选「填满」 |

## 主题包改了什么

- **底色**：纯白 `#FFFFFF`，明暗各一套
- **无边框**：`borderWidth: 0`、`hairlineWidth: 0`、`rimOpacity: 0`，所有描边色改成与背景同色
- **字号**：`readingScale: 0.85`（App 允许的最小值）
- **主视觉**：新对话页用 App 内置鲸鱼（自带摇尾动画），颜色跟随主题 = 墨黑
- **强调色**：墨黑 `#111112`，不再是默认的雾蓝

## 配套的 App 改动

主程序 `dsh-Go` 分叉里改了这几处（不在本仓库）：

| 位置 | 改动 |
|---|---|
| `app/lib/ui/chat/widgets/whale_tail.dart` | 鲸尾 `#4D6BFE` 蓝 → `#111112` 墨黑 |
| `app/lib/ui/shell/brand_glyph.g.dart` | 品牌 logo 渐变 → 黑白 |
| `app/lib/themes/accent.dart` | 默认强调色 雾蓝 `#4B67B4` → 墨黑 `#111112` |
| `app/android/.../res/mipmap-*` | 应用图标 60 张 → 黑鲸鱼 |
| `app/android/.../res/drawable/ic_launcher_*_background.xml` | 图标背景 蓝渐变 → 白 |
| `app/assets/agents/dsh.png` | 抽屉 DSH 图标 蓝鲸鱼 → 黑鲸鱼 |

对应仓库：<https://github.com/zpc475592680/dsh-Go>

## 说明

- 主题包是纯配置（`theme.json`），不执行任何代码
- 开机动画 1080×2400 / 30fps / 5.4 秒 / 带启动音
- 素材源自 DeepSeek 官方矢量路径，非商用
