# AutoJs6 抖音自动化脚本使用指南

## 功能说明

这个脚本可以实现：
1. ✅ 定时唤醒手机屏幕
2. ✅ 自动输入密码解锁
3. ✅ 自动打开抖音应用
4. ✅ 执行自动化任务（浏览视频、点赞等）
5. ✅ 任务完成后退出应用
6. ✅ 自动息屏

## 使用前准备

### 1. 安装 AutoJs6
- 下载并安装 AutoJs6 应用
- 官方地址：https://github.com/SuperMonster003/AutoJs6

### 2. 开启必要权限
在 AutoJs6 中开启以下权限：
- ✅ **无障碍服务**（必须）
- ✅ **悬浮窗权限**（必须）
- ✅ **后台弹出界面**（推荐）
- ✅ **电池优化白名单**（推荐，防止被杀后台）
- ✅ **自启动权限**（推荐）

### 3. 配置脚本参数

编辑 `main.js` 文件中的 `CONFIG` 对象：

```javascript
const CONFIG = {
    // 你的解锁密码
    unlockPassword: "1234",
    
    // 抖音包名（一般不需要改）
    douyinPackage: "com.ss.android.ugc.aweme",
    
    // 任务执行时长（毫秒）
    taskDuration: 60000, // 60秒
    
    // 定时任务配置
    schedule: {
        enabled: true,
        times: ["09:00", "15:00", "21:00"] // 每天执行的时间
    }
};
```

## 重要配置说明

### 密码解锁坐标调整

脚本中的密码键盘坐标可能需要根据你的手机调整。找到 `inputDigit` 函数：

```javascript
let baseX = device.width * 0.25;  // 调整这个值
let baseY = device.height * 0.5;  // 调整这个值
let spacing = device.width * 0.25; // 调整按键间距
```

**调试方法：**
1. 在 AutoJs6 中使用"布局分析"工具查看密码键盘的坐标
2. 或者使用"坐标获取"功能手动点击获取坐标
3. 修改 `baseX`、`baseY` 和 `spacing` 的值

### 滑动解锁调整

如果你的手机是滑动解锁，修改 `wakeUpScreen` 函数中的滑动参数：

```javascript
swipe(起始X, 起始Y, 结束X, 结束Y, 持续时间);
```

## 设置定时任务

### 方法1：使用 AutoJs6 内置定时任务
1. 打开 AutoJs6 应用
2. 长按 `main.js` 脚本
3. 选择"更多" -> "定时任务"
4. 添加执行时间（如：每天 09:00、15:00、21:00）
5. 保存

### 方法2：使用系统定时任务
可以配合 Tasker 等自动化工具使用

## 自定义任务

在 `executeTask()` 函数中添加你的自动化逻辑：

```javascript
function executeTask() {
    // 示例1：自动浏览视频
    autoWatchVideos();
    
    // 示例2：自动点赞前10个视频
    // autoLikeVideos(10);
    
    // 示例3：自动关注
    // autoFollow();
    
    // 添加你自己的任务...
}
```

## 常见问题

### Q1: 脚本无法唤醒屏幕？
**A:** 检查是否授予了无障碍权限，部分手机需要额外的"修改系统设置"权限

### Q2: 无法解锁屏幕？
**A:** 
- 检查密码是否正确
- 使用布局分析工具调整密码键盘坐标
- 某些手机的锁屏界面可能需要先滑动才能显示密码输入

### Q3: 无法息屏？
**A:** 息屏需要特殊权限：
- Root 权限
- 或使用 ADB 授权：`adb shell pm grant org.autojs.autojs6 android.permission.WRITE_SECURE_SETTINGS`

### Q4: 定时任务不执行？
**A:** 
- 确保 AutoJs6 在电池优化白名单中
- 开启自启动权限
- 部分手机需要锁定后台（在最近任务中下拉锁定）

### Q5: 脚本执行到一半停止？
**A:** 
- 检查是否被系统杀后台
- 增加 `sleep()` 等待时间
- 使用 `console.log()` 调试定位问题

## 安全提示

⚠️ **重要提醒：**
1. 不要在脚本中硬编码密码，建议使用加密存储
2. 注意抖音的反爬虫机制，不要过于频繁操作
3. 建议添加随机延迟，模拟真人操作
4. 遵守平台规则，避免账号被封

## 调试技巧

### 开启日志
脚本已包含详细日志，运行时会显示悬浮窗控制台

### 单步测试
可以注释掉部分代码，单独测试某个功能：

```javascript
// 只测试唤醒和解锁
wakeUpScreen();
unlockScreen();
```

### 使用布局分析
AutoJs6 提供了强大的布局分析工具，可以：
- 查看控件信息
- 获取坐标
- 测试点击效果

## 进阶功能

### 添加通知
```javascript
// 任务完成后发送通知
function sendNotification() {
    notification.post("抖音自动化", "任务执行完成");
}
```

### 错误重试
```javascript
function mainWithRetry() {
    let maxRetries = 3;
    for (let i = 0; i < maxRetries; i++) {
        try {
            main();
            break;
        } catch (e) {
            console.error(`第 ${i+1} 次尝试失败：${e}`);
            if (i === maxRetries - 1) throw e;
            sleep(5000);
        }
    }
}
```

### 截图保存
```javascript
// 执行任务时截图
function captureScreen() {
    let img = captureScreen();
    images.save(img, "/sdcard/autojs_screenshot.png");
    img.recycle();
}
```

## 许可说明

本脚本仅供学习交流使用，请勿用于商业用途或违反平台规则的行为。
