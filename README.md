# 寸照

<p align="center">
  <img src="images/logo.png" width="128" alt="寸照" />
</p>

<p align="center"><b>离线证件照制作，发丝都清楚。照片不出本机。</b></p>

选规格、导入照片（支持多选与拖入），本机即可完成抠图、单脸校验、裁切与换底，导出 PNG / JPEG。  
不联网、不上传、不依赖 Python 或独立显卡。

## 能做什么

- **199 种规格（去重校准）**：一寸二寸、四六级、教资、学信网、社保卡、各国签证等，支持空格多词搜索（如「一寸 蓝底」「社保 350」）
- **离线正装换装**：内置 43 套男装 / 女装 / 儿童正装模板，100% 本机 CPU 合成、保留原人脸五官，支持上下 / 左右 / 肩宽微调，并按规格实施红/黄/绿三级合规提醒
- **冲印排版照**：支持 6 寸（4R）/ 5 寸（3R）/ A4 一键自动最大张数排版与 300 DPI 直出（含可选裁剪线）
- **制作页高效精修**：页内免重抠图切换规格、头顶留白与人像缩放微调、长按对比原图
- **批量制作与底色自由**：多选或拖入批量处理；规格预设色 + 自定义颜色换色免重跑；PNG/JPEG 精准 DPI 与按 KB 上限压缩
- **完全离线**：启动后不访问网络，照片始终留在你的电脑上，离开或退出自动清理临时预览缓存

## 软件截图

首页支持热门规格浏览与多词筛选；制作页一站式完成换底色、43 套离线正装换装、构图微调、长按对比原图与 300 DPI 冲印排版照直出。

<p align="center">
  <img src="images/index-1.png" width="860" alt="首页：浏览热门证件照规格" />
</p>
<p align="center"><em>首页：199 种校准规格分类浏览，支持快捷搜索（⌘K）与拖入批量制作</em></p>

<p align="center">
  <img src="images/index-2.png" width="860" alt="制作页：离线正装换装与实时微调" />
</p>
<p align="center"><em>制作页 · 离线正装换装：43 套男/女/儿童正装本机 CPU 合成，支持上下/左右/肩宽微调与按住对比原图</em></p>

<p align="center">
  <img src="images/index-3.png" width="860" alt="制作页：6 寸冲印排版照（300 DPI）" />
</p>
<p align="center"><em>制作页 · 冲印排版照：6 寸 / 5 寸 / A4 自动排布最大张数，支持裁剪线与 300 DPI 高清直出</em></p>

<p align="center">
  <img src="images/index-4.png" width="860" alt="规格搜索与首页底部官网小程序入口" />
</p>
<p align="center"><em>规格搜索与底栏：输入「教师」精准区分教资认定/笔试各版本，底部直达项目官网与小程序</em></p>

## 微信小程序

电脑之外，微信里也可以做证件照。搜规格、换底色、做排版照，常用尺寸、签证和考试报名都能选。

<p align="center">
  <img src="images/粉色证件照小程序宣传海报.png" width="320" alt="寸照微信小程序" />
</p>
<p align="center"><em>微信小程序：搜索尺寸、换底色、制作排版照</em></p>

## 下载

当前版本 **[0.1.1](https://github.com/yuanmomoya/cun-zhao-package/releases/tag/v0.1.1)**，可从 [GitHub Releases](https://github.com/yuanmomoya/cun-zhao-package/releases) 或夸克网盘下载对应平台安装包，也可访问 [项目官网](https://devxiaoyuan.com/software/cun-zhao)。

| 平台 | GitHub | 夸克网盘 | 状态 |
|---|---|---|---|
| macOS 13.3+（Apple Silicon） | [`cun-zhao_0.1.1_aarch64.pkg`](https://github.com/yuanmomoya/cun-zhao-package/releases/download/v0.1.1/cun-zhao_0.1.1_aarch64.pkg) | [网盘下载](https://pan.quark.cn/s/cac8e13139bb) | 推荐。安装时去掉隔离标记，避免「已损坏，无法打开」 |
| macOS 13.3+（Apple Silicon） | [`cun-zhao_0.1.1_aarch64.dmg`](https://github.com/yuanmomoya/cun-zhao-package/releases/download/v0.1.1/cun-zhao_0.1.1_aarch64.dmg) | [网盘下载](https://pan.quark.cn/s/cac8e13139bb) | 拖到「应用程序」。若仍提示已损坏，改用 pkg |
| Windows 10/11 x64 | [`cun-zhao_0.1.1_x64-setup.exe`](https://github.com/yuanmomoya/cun-zhao-package/releases/download/v0.1.1/cun-zhao_0.1.1_x64-setup.exe) | [网盘下载](https://pan.quark.cn/s/cac8e13139bb) | 已发布 · 简体中文安装程序；未签名时 SmartScreen 选「仍要运行」；需 WebView2（Win11 自带） |

建议 64 位系统、内存 8GB 以上、预留约 350MB 磁盘空间。macOS 需 Apple Silicon 且系统为 13.3 或更高；Windows 为 x64。

## 0.1.1 更新说明

- **新增纯离线正装换装**：内置 43 套男装 / 女装 / 儿童正装模板与 6 分类人体解析，自动按真实领口轮廓无缝贴合，100% 保留原图人脸五官像素，支持上下 / 左右 / 肩宽微调，并按考试/证照合规风险提供三级提示
- **新增冲印排版照**：支持 6 寸 / 5 寸 / A4 纸张自动横竖排布最大张数，300 DPI 高清直出（支持外侧裁剪辅助线）
- **制作页体验升级**：支持页内免重抠图切换规格、头顶留白与缩放微调、按住对比原图；修复大批量照片与外部磁盘预览问题，优化推理速度与内存占用（ONNX Session 空闲自动释放）
- **导出合规升级**：JPEG 写入 JFIF 300/350 DPI、不透明 PNG 自动 RGB8 瘦身、并行体积探测更快更准
- **全新视觉与入口**：换装 Apple HIG 风格新图标，首页底部新增官网直达与「寸照」小程序码

## 0.1.0 更新说明

首个对外版本，面向日常办证、考试报名、签证材料。

- 本机完成抠图、单脸校验、裁切与换底，照片不出本机
- 内置 201 种证件照规格，支持搜索与批量制作
- 导出 PNG / JPEG；JPEG 会按规格体积上限自动压缩
- macOS 安装包已做临时签名，系统下限为 macOS 13.3；请优先安装 pkg
- 同时提供 Windows 10/11 x64 安装包

## 安装注意

1. 从 [Releases](https://github.com/yuanmomoya/cun-zhao-package/releases) 或上方夸克网盘下载，按系统选择文件。
2. **macOS**：优先下载 `cun-zhao_0.1.1_aarch64.pkg` 并安装。它会去掉下载带来的隔离标记，避免提示「已损坏，无法打开」。若使用 dmg，把「寸照」拖到「应用程序」；若仍提示已损坏，改用 pkg。
3. **Windows**：若 SmartScreen 拦截，选「更多信息」→「仍要运行」；Win10 需已安装 [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)。
4. 安装到当前用户即可，一般不需要管理员权限。

部分考试报名明确要求「不得修图 / 不得换装」，请以报考机构为准。

## 关注作者

<p align="center">
  <img src="images/wx-logo.png" width="280" alt="程序员小袁 微信公众号：扫码关注" />
</p>

<p align="center">微信扫描上方二维码，关注公众号 <b>程序员小袁</b><br/>编程干货 · 开发笔记 · AI 工具</p>

## 赞赏

如果寸照帮到了你，可以扫码请作者喝杯咖啡。

<p align="center">
  <img src="images/Donation-Code.jpg" width="320" alt="赞赏码" />
</p>
