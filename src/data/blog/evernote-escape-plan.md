---
title: 印象笔记逃跑计划 - 上
pubDatetime: 2026-12-25T07:03:58Z
cover: /images/cover-evernote-escape.jpg
description: 印象笔记中国版现在把多个笔记导出 html 格式的方式去掉了，只有是那个恶心的加密 notes 格式，用户完全没法批量导出自己的个人笔记到其他平台，完全不当人。于是，我就自己做了个印象笔记导出工具：yinxiang-notes-export。
draft: false
tags:
  - 印象笔记
  - yinxiang-notes-export
  - 软件工具
  - Markdown
  - 开源
---

![封面图](/images/cover-evernote-escape.jpg)

## 印象笔记的糟心体验

一转眼又是一年的年终总结时间，又面临着如何把平时记在印象笔记里的工作日记导出来的💩问题了！

印象笔记中国版现在把多个笔记导出 html 格式的方式去掉了，只有是那个恶心的加密 notes 格式，而且这个密钥还在服务端保存，只保留了单个笔记的 html 导出能力，用户完全没法批量导出自己的个人笔记到其他平台，完全不当人。

于是，我就自己做了个印象笔记导出工具：[yinxiang-notes-export](https://github.com/wuruofan/yinxiang-notes-export)。

我是印象笔记很多年的老用户了，2020 年刚出“超级笔记”的那会儿，“双十一”一下子买了十年的专业会员，2030 年 11 月才到期，有图为证。

![会员时间](/images/yinxiang-vip-date.png)

说实话现在有点后悔，这六年时间核心笔记的功能迭代的少之又少，感觉就像没人维护了一样，到现在还有丢数据的 bug。

比如当一个笔记打开时间较长，放在那里，电脑锁屏或者离开一段时间，回来的时候最好切换下笔记，因为很可能当前展示的笔记状态并不是最新的，而是某个旧时间节点的笔记，如果你没切换直接修改笔记，就会覆盖掉中间一部分改动。

再比如，当笔记较长时，卡顿非常明显。再再比如，那个图片插入之后大小调整之后，切个笔记可能大小又变回去了。

反正就是感觉鸡肋，新的笔记软件也没选好，Obsidian、AppFlowy、Joplin、Logseq 等等都试了，还没找到特别满意的，所以，这篇就叫做《逃跑计划-上》吧。

## 印象笔记导出工具

市面上其实已经有开源的印象笔记导出工具了，比如 [evernote-backup](https://github.com/vzhd1701/evernote-backup)，一个命令行工具，用起来还要敲命令挺麻烦的，而且默认就是全量导出，不太方便。

我这么多年几千篇笔记，好多其实已经过时了，完全可以不用导出，于是就自己动手做了一个。

![导出界面](/images/yinxiang-notes-export.png)

界面差不多就上面这样，左边勾要导的笔记本，右边勾里面的笔记，也能跨笔记本勾选，支持搜索。选中之后点「导出选中」，支持“断点续导”，想全要的话直接点「导出全部笔记本」。

![导出记录](/images/yinxiang-export-records.png)

导出一次，Markdown 和 ENEX 两个包都会生成，Markdown 会自动下载，ENEX 可以到「导出记录」里下载。导出 Markdown 时链接格式可以选，而 ENEX 是印象笔记/Evernote 的通用导出格式，很多其他笔记软件都能直接导入。

## 安装方法

### 0.安装 Node.js

依赖 Node.js 版本 ≥ 20.0.0。

需要先安装 node，不会做可以把这一节发给 WorkBuddy/Trae 之类的 AI 工具，都有免费积分可用。

### 1.克隆并运行本仓库

```bash
git clone https://github.com/wuruofan/yinxiang-notes-export.git
cd yinxiang-notes-export
npm install
npm start
```

### 2.创建开发者 token

然后去印象笔记的 [Developer Token 页面](https://app.yinxiang.com/api/DeveloperToken.action) 创建一个 token，点击 "Create a developer token"，把 Developer Token 和 NoteStore URL 复制出来。

浏览器地址栏打开 [http://localhost:3000](http://localhost:3000)，在「设置」里把 `Token` 和 `NoteStore URL` 填进去点验证，保存即可。

### 3.导出笔记

「导出」标签页点击左侧笔记栏上方的「重新同步」按钮，会从印象笔记缓存笔记本和笔记列表，之后选择你想要的笔记导出即可。

## 最后

各位还在使用印象笔记的朋友可以试试，起码自己的笔记数据可以自己做主了。新笔记软件我还在找，还剩四年的会员我暂时印象笔记先苟一苟，要是找不到就自己找个开源的改改算了。

最后的最后，祝各位开心吧。
