# 开口学 · KaiKou

> 小学到高中的**英语背单词**应用：多版本教材同步、逐词发音评测、真人语音朗读完整名著、人机对话、四六级考研词书。

一句话：**让孩子开口说英语，而不是只背单词表。**

![首页](screenshots/01-home.png)

![设置](screenshots/02-settings.png)

## 功能特性

| 模块 | 说明 |
|---|---|
| 多版本教材 | 人教版（小学/初中/高中）、外研社、北师大、沪教牛津，按单元同步 |
| 四种练法 | 学习（三档自评）/ 测验（四选一连击）/ 跟读（麦克风评分）/ 默写（听音拼写）|
| 智能复习 | SM-2 间隔重复算法，到期词优先、随机打乱、遗忘曲线 |
| 错题本 | 自动收录答错词，可一键重学或标记为已会 |
| 朗读名著 | Project Gutenberg 完整原文：安徒生童话、小王子、爱丽丝、福尔摩斯、双城记等 9 本 / 1665 篇 |
| 人机对话 | 20 个生活场景，AI 提问 + 麦克风回答 + 发音评分 |
| 趣味闯关 | 30 关三星评分，词汇按词频由易到难 |
| 家长控制 | 4 位密码保护设置、每日时长限制、自定义奖励 |
| 数据统计 | 学习时长、正确率、记忆曲线、成就徽章（20 枚）|

## 快速开始（Docker）

```bash
docker run -d \
  --name kaikouxue \
  --restart unless-stopped \
  -p 18090:8080 \
  -p 18443:18443 \
  -v $(pwd)/kaikouxue-data:/data \
  xiaoluya/kaikouxue@sha256:14bcfad6f0fcc060cb1f326864454eba7a7b2551379ff065b9e08db2e97572b7
```

打开 http://NAS-IP:18090 即可使用。

> **麦克风功能需要 HTTPS**：浏览器规定非 HTTPS 页面禁止访问麦克风。
> 用 `https://NAS-IP:18443` 访问（自签名证书，浏览器提示时选择「继续前往」）。
> 语音识别在 **Microsoft Edge** 上最稳。

### docker compose

```yaml
services:
  kaikouxue:
    image: xiaoluya/kaikouxue@sha256:14bcfad6f0fcc060cb1f326864454eba7a7b2551379ff065b9e08db2e97572b7
    container_name: kaikouxue
    restart: unless-stopped
    ports:
      - "18090:8080"
      - "18443:18443"
    environment:
      TZ: Asia/Shanghai
      PORT: 8080
      DATA_DIR: /data
    volumes:
      - ./kaikouxue-data:/data
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:8080/api/bootstrap"]
      interval: 30s
      timeout: 5s
      retries: 3
```

## 数据与隐私

- 全部数据保存在本地 `/data`（SQLite），**不上传任何服务器**
- 无账号、无追踪、无广告
- 发音使用微软 Edge TTS（在线合成），词库/名著数据随镜像内置

## 完全免费

**全部功能免费，无需激活码、无需注册。**

包括：人教版 / 外研社 / 北师大 / 沪教牛津全部教材、四六级 / 考研 / 雅思 / 托福 / GRE 词书、4000 核心词、常见短语、20 个场景人机对话、9 本名著全文朗读、30 关闯关、成就徽章。

使用中遇到问题或想要新功能，联系作者 QQ **435675554**。

## 镜像与版本策略

镜像 **tag 固定 `1.0.0`**，版本差异用 **digest** 区分，发布时按 digest 锁定：

| 项目 | 值 |
|---|---|
| 仓库 | `xiaoluya/kaikouxue` |
| tag | `1.0.0`（固定不变） |
| 当前 digest | `sha256:14bcfad6f0fcc060cb1f326864454eba7a7b2551379ff065b9e08db2e97572b7` |
| 架构 | `linux/amd64` + `linux/arm64` |

推荐按 digest 拉取（不可变，永远拿到这一版）：

```bash
docker pull xiaoluya/kaikouxue@sha256:14bcfad6f0fcc060cb1f326864454eba7a7b2551379ff065b9e08db2e97572b7
```

## 安装到飞牛 fnOS

**直接下载：** [com.xiaolurenya.kaikouxue_1.0.10_all.fpk](https://github.com/xiaolurenya/kaikouxue/releases/download/v1.0.0/com.xiaolurenya.kaikouxue_1.0.10_all.fpk)（27 KB，x86 + ARM 合包，已签名）

或到 [Releases](https://github.com/xiaolurenya/kaikouxue/releases) 页面下载。

安装后应用中心会出现「开口学」，端口 18090 / 18443，数据保存在 `/var/apps/com.xiaolurenya.kaikouxue/shares/kaikouxue/data`。

## 许可

本项目仅提供镜像与使用说明，核心源码不公开。
词表来自 [qwerty-learner](https://github.com/RealKai42/qwerty-learner)，词典来自 [ECDICT](https://github.com/skywind3000/ECDICT)，名著全文来自 [Project Gutenberg](https://www.gutenberg.org/)。

## 联系

- QQ：435675554（激活码 / 问题反馈 / 功能建议）


## 飞牛 fnOS 安装

在应用中心手动安装 [v1.1.0 FPK](https://github.com/xiaolurenya/kaikouxue/releases/download/v1.1.0/com.xiaolurenya.kaikouxue_1.1.0_all.fpk)，默认端口 18090。首次打开需设置家长密码。

## 手机 APP

[下载 Android 版](https://github.com/xiaolurenya/moyu-app)
