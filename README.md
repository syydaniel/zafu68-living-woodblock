# 活的版画

<!-- series:head 由 syydaniel/skills 生成，请到那边改 -->
<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/zafu68-living-woodblock-dark.svg"><img src="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/zafu68-living-woodblock-light.svg" width="100%" alt="活的版画：把校园照片做成会动的木刻版画"></picture>
<!-- /series:head -->

浙江农林大学 68 周年校庆的宣传片，我做的，110 秒。校门、东湖、图书馆，都是先照着真实的照片画成江南木刻版画的样子，再让它动起来。竹林没有用照片，是写代码画的。

[![东湖和图书馆](images/stills/037_library_lake.jpg)](https://www.bilibili.com/video/BV1CTHL6uEky/)

[在 B 站看成片](https://www.bilibili.com/video/BV1CTHL6uEky/)。

学校里的那些地方都有照片可以对上：校友总会收集的老照片、学校公众号发过的，还有指导老师陈胜伟提供的几张。画的时候只换画风，不编没有的景，画面里也没有人。

旁白和结尾那句「生日快乐」是周文韬录的，真人声音。脚本是我让 Claude Code 写的，画版画用的是 GPT Image（通过 Codex 调用），动起来的镜头有一部分是 Seedance 2.5，其余是代码和 three.js，最后在达芬奇里合到一起。

## 成片规格

| 项目 | 规格 |
|---|---|
| 时长 | 110 秒，每秒 25 帧 |
| 画面 | 1920×1080 |
| 声音 | 立体声，-16 LUFS；另外有一版要戴耳机听，声音会绕着头转 |
| 机器 | 一台 MacBook Pro，M3 Max，128 GB 内存 |
| 软件 | DaVinci Resolve Studio 21.1、FFmpeg、Python、Node.js、three.js，用到的模型见 [ASSETS.md](ASSETS.md) |

## 整体流程

```mermaid
flowchart TD
    VO["文案与真人配音<br/>逐句切分、字幕对时"] --> T["镜头表 edit18.py<br/>27 个镜头各在几秒"]
    P["真实照片<br/>老照片、学校照片、指导老师的照片"] --> K["木刻版画关键帧<br/>Codex 重绘，只改画风"]
    K --> AI["AI 视频<br/>Seedance 2.5 首帧 / 首尾帧，16 段"]
    K --> C["代码镜头<br/>小星球、拼贴、校训刻字、片尾贺卡"]
    B["竹林 GLSL 引擎"] --> E
    AI --> E["剪辑与镜头处理<br/>按运动变速、去顿挫、转场、字幕"]
    C --> E
    T --> E
    T --> S["声音<br/>配音处理、Python 作曲、音效、8D、混音"]
    E --> X["导出素材 export18.py<br/>ProRes 与 plan.json"]
    TH["three.js 落叶叠加层"] --> DV
    X --> DV["达芬奇脚本装配<br/>build_resolve.py"]
    S --> DV
    DV --> OUT["成片 1080p，25 fps<br/>立体声、8D 双耳、手机预览"]
```

做的时候定了两条规矩。

- 所有时间都写在镜头表里，也就是 `work/v16k/edit18.py`。每个镜头的起止、取哪段素材、怎么变速、转场在哪里、每一行字幕什么时候出现，都写在里面。导出素材、对配乐、放音效和搭达芬奇时间线的时候，读的都是这一份。
- 画面统一成一种风格。除了竹林，镜头都先画成同一套木刻版画的关键帧，再用 AI 视频、代码或 three.js 让它动起来。AI 视频每段只生成一次，看完把能用的部分记下来，有瑕疵的地方剪辑时裁掉，或者用转场遮住。

## 文档目录

按制作顺序阅读：

| 章节 | 内容 |
|---|---|
| [00 制作环境与工具链](docs/00_制作环境与工具链.md) | 机器与软件版本、两个 Python 环境、AI 助手怎样调用 Codex、LibTV 和达芬奇、全片约定与目录 |
| [01 文案、配音与时间表](docs/01_文案配音与时间表.md) | 旁白全文、真人配音的切句与结尾补录的匹配、字幕逐句对时、全片 27 个镜头的时间表 |
| [02 照片变成版画关键帧](docs/02_照片变成版画关键帧.md) | 真实照片的来源与清理、代码排版、Codex 批量重绘、提示词规则、每一张关键帧 |
| [03 AI 视频：Seedance 2.5](docs/03_AI视频_Seedance.md) | LibTV 与 Seedance 2.5、首尾帧接力、提示词写法、提交与下载、逐段质检、16 段的完整提示词 |
| [04 代码镜头、竹林引擎与 three.js](docs/04_代码镜头竹林与three.js.md) | 小星球开场、卡片拼贴、研究图版、校训刻字、静帧推移与叠加层、竹林 GLSL 引擎、three.js 落叶 |
| [05 剪辑与镜头处理](docs/05_剪辑与镜头处理.md) | 镜头表怎样变成画面、按运动量变速、AI 视频去顿挫、手柄、全部转场的算法与位置、字幕样式 |
| [06 片尾：校庆生日贺卡](docs/06_片尾_校庆生日贺卡.md) | 年轮从髓心一圈圈长出，校名印出，“生日快乐”与配乐全奏和弦同时落在 106 秒 |
| [07 声音](docs/07_声音.md) | 配音处理链、Python 作曲与采样音源渲染、CLAP 筛选音效、音效设计、8D 双耳、混音到 -16 LUFS |
| [08 达芬奇装配、输出与检查](docs/08_达芬奇装配输出与检查.md) | 导出素材与 plan.json、用脚本装配时间线、渲染与交付、跳变扫描、接缝联络表、响度检查 |

第三方软件、模型、素材和数据的来源与许可见 [ASSETS.md](ASSETS.md)。

## 截图

| | |
|---|---|
| ![开场：宣纸上的“一粒种”](images/stills/003_planet_seed.jpg) | ![翅果落地发芽（AI 视频）](images/stills/016_seedling.jpg) |
| 开场：宣纸上的“一粒种” | 翅果落地发芽（AI 视频） |
| ![建校初期的天目林学院校门（老照片重绘）](images/stills/017_tianmu_gate.jpg) | ![今天的校门](images/stills/026_today_gate.jpg) |
| 建校初期的天目林学院校门（老照片重绘） | 今天的校门 |
| ![东湖与图书馆，二十年后岸边成林（AI 视频）](images/stills/037_library_lake.jpg) | ![树苗长成挂满翅果的大槭树（AI 视频与 three.js 落叶）](images/stills/042_maple.jpg) |
| 东湖与图书馆，二十年后岸边成林（AI 视频） | 树苗长成挂满翅果的大槭树（AI 视频与 three.js 落叶） |
| ![博览古今：木化石](images/stills/061_petrified_wood.jpg) | ![校训石“求真敬业”金字刻出](images/stills/077_motto.jpg) |
| 博览古今：木化石 | 校训石“求真敬业”金字刻出 |
| ![黑天鹅（AI 视频）](images/stills/089_swans.jpg) | ![片尾：年轮贺卡，10.25 校庆](images/stills/107_birthday_ending.jpg) |
| 黑天鹅（AI 视频） | 片尾：年轮贺卡，10.25 校庆 |

全片联系表（每 4 秒一帧）：

![全片联系表](images/contact_sheet.jpg)

## 仓库结构

```
zafu68-living-woodblock/
├── README.md
├── ASSETS.md          第三方软件、模型、素材与内容来源：链接、许可、在片中的用途
├── docs/              按制作顺序的 9 章文档
├── scripts/           最终流程实际用到的脚本，按章节分文件夹
│   ├── 00_tools/          环境配置
│   ├── 01_text_voice/     配音切句与字幕对时的数据和脚本
│   ├── 02_keyframes/      照片收集、排版、Codex 批量任务与提示词
│   ├── 03_ai_video/       AI 视频质检脚本与 16 段的参数和提示词（clips.json）
│   ├── 04_code_shots/     代码镜头、竹林 GLSL 引擎（zafu_v1/）、three.js 落叶（libtv_jobs/fx/）
│   ├── 05_edit/           镜头表 edit18.py、变速、去顿挫、转场
│   ├── 06_ending/         片尾贺卡的 Codex 任务
│   ├── 07_sound/          作曲、音效设计、混音；共用声音引擎（naiwa_engine/）
│   └── 08_resolve_output/ 导出素材、达芬奇装配、检查
├── images/            成片截图与全片联系表
├── LICENSE            代码：MIT
└── LICENSE-docs.md    文档：CC BY 4.0；截图：保留所有权利
```

每个章节文件夹里保留原工程的相对路径。例如原工程的 `work/v16k/edit18.py` 在仓库里是 `scripts/05_edit/work/v16k/edit18.py`。文档里提到脚本时写的都是原工程路径，前面加上章节文件夹就能找到。脚本里的个人目录已经改写成 `~`，详见 [scripts/README.md](scripts/README.md)。

本仓库只放脚本、数据和文档，不放视频、照片、配音和模型文件；照片和配音的来源见 [ASSETS.md](ASSETS.md)。

## 致谢

- 配音：周文韬
- 指导老师：陈胜伟
- 老照片：浙江农林大学校友总会“母校印记”“忆母校的门”栏目，浙江农林大学官网与官方公众号

## 许可

代码是 [MIT](LICENSE)，文档是 [CC BY 4.0](LICENSE-docs.md)，截图保留所有权利。照片、校名和标志归学校和各自的作者，见 [ASSETS.md](ASSETS.md)。
