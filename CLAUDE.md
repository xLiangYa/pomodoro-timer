# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

单文件桌面番茄钟应用，纯 HTML/CSS/JS 实现，零依赖，双击 `index.html` 即可在浏览器中使用。

## 运行方式

直接打开 `index.html`（双击或在浏览器中打开）。无构建步骤、无包管理器、无服务器。

## 架构要点

所有代码在 `index.html` 单文件中，分三层：
- **HTML** (`<body>`) — 计时器环形区域、模式切换标签栏、控制按钮、统计行、任务列表、设置弹窗
- **CSS** (`<style>`) — CSS 变量定义在 `:root`，番茄红 `#E74C3C` 为主色调，各组件样式按区块组织
- **JS** (`<script>`) — 所有逻辑

### JS 代码结构

```
DOM引用 ($timer, $ring, $btnStart, ...)
↓
常量 RING_CIRC = 2π×126 ≈ 791.68 (SVG 圆周长)
↓
状态对象: state / settings / stats / tasks
↓
持久化: loadAll() / saveAll() → localStorage key: 'pomodoro_data'
↓
音频: Web Audio API (getAudioCtx / playBeep / playAlarm)
↓
通知: Notification API (notify / requestNotification)
↓
渲染函数: renderTimer / renderModeLabel / renderModeTabs / renderSessionDots / renderStartBtn / renderStats / renderTasks
↓    (全部渲染由 renderAll() 统一调用)
↓
计时逻辑: startTimer / stopTimer / toggleTimer / tick / resetTimer / switchMode / onSessionComplete
↓
任务逻辑: addTask / toggleTask / deleteTask
↓
设置弹窗: openSettings / closeSettings / saveSettings
↓
init() — 加载数据、检查新天、渲染、保存
```

### 关键数据流

- `state.timeLeft` 驱动一切（秒级倒计时）
- 计时结束 → `onSessionComplete()` → 播放提示音 + 桌面通知 → 自动切换模式
- 所有状态变更后调用 `saveAll()` 持久化到 localStorage
- 长休息间隔由 `state.workSessions % settings.longBreakInterval === 0` 判定

### 模式系统

`MODES` 字典定义三种模式：`work` (番茄红)、`shortBreak` (绿)、`longBreak` (蓝)。模式切换通过 `resetTimer(mode)` 实现，运行中切换会弹出 confirm 确认。

### SVG 进度环

半径 126px 的圆，`stroke-dasharray` 固定为圆周长，`stroke-dashoffset` 按剩余时间比例计算。用 CSS transition 平滑动画（`stroke-dashoffset 1s linear`）。

### 设置项（均在 localStorage 中持久化）

- `workDuration` — 专注时长，1–120 分钟
- `shortBreakDuration` — 短休息，1–60 分钟
- `longBreakDuration` — 长休息，1–60 分钟
- `longBreakInterval` — 几次番茄后长休息，1–10

### 键盘快捷键

- `Space` — 开始/暂停（焦点不在输入框时）
- `Escape` — 关闭设置弹窗
- `Enter` — 在任务输入框中添加任务
