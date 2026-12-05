---
title: 2026-12-05-0925 运行记录
---

# 2026-12-05-0925

**结论：中断：进程被外部终止（事件类型未知：没收到控制台事件，可能是被强制结束、断电或直接关机）**

- 游戏日：2026-12-05
- 开始 / 结束：09:25:27 / —（最后一次落盘 09:38:59）
- 库存识别：本次做了，识别到 84 种物品
- 剿灭：自动剿灭已取消
- 理智药：本次没有预扣理智药；不使用普通理智药和源石；继续使用 2 天内过期的理智药
- 刷的关卡：**DS-8**
- 选关理由：有开放中的活动关：DS-8（星星不愿入睡·类凝结核 433）、DS-7（星星不愿入睡·凝胶 526）、DS-6（星星不愿入睡·酮凝集组 521）；DS-8 的掉落 类凝结核 库存最少（433）

## 准备阶段

- ⚠️ 这次运行没能正常结束，本记录由下次启动时根据进行中标记补写，内容截至进程被终止前最后一次落盘（2026-12-05 09:38:59）
- 被终止时所处阶段：阶段 B：公招 / 基建 / 刷理智 / 信用 / 领取奖励
- 没有收到任何控制台事件（进程被直接结束，或处理函数没来得及执行）
- MAA v6.23.3，已是最新稳定版
- MuMu 6.8.14.0（不自动更新）
- MuMu 由脚本启动，19s 后 adb 就绪
- 明日方舟 2.8.01，已是最新
- MaaResource：更新失败，沿用本地版本（2026-12-02 07:13:25.000）
- MaaCore v6.23.3；资源加载 maa: ok；MaaResource: ok；ota: ok
- 无人机：赤金估算库存 195 ≥ 150，无人机加速贸易站

## 任务

| 任务 | 结果 | 开始 | 结束 | 备注 |
|---|---|---|---|---|
| 开始唤醒 | ✅ 完成 | 09:30:34 | 09:31:33 |  |
| 库存识别 | ✅ 完成 | 09:31:34 | 09:31:44 |  |
| 自动公招 | ✅ 完成 | 09:31:45 | 09:32:29 |  |
| 基建换班（无人机 Money） | ⏳ 未结束 | 09:32:29 |  | 09:38:57 ProcessTask ProcessTask<br>09:38:59 ProcessTask ProcessTask<br>09:38:59 ProcessTask ProcessTask |
| 理智作战 DS-8 | — 未执行 |  |  |  |
| 信用收支 | — 未执行 |  |  |  |
| 领取奖励 | — 未执行 |  |  |  |
| 每日免费单抽 | — 未执行 |  |  |  |

## 公招

| 识别到的 Tags | 最高星级 |
|---|---|
| 辅助干员 / 远程位 / 控场 / 爆发 / 生存 | 5★ |
| 重装干员 / 辅助干员 / 新手 / 近卫干员 / 群攻 | 3★ |
| 先锋干员 / 治疗 / 费用回复 / 削弱 / 位移 | 4★ |
| 近卫干员 / 医疗干员 / 远程位 / 新手 / 群攻 | 3★ |
| 先锋干员 / 近战位 / 群攻 / 狙击干员 / 费用回复 | 3★ |
| 狙击干员 / 特种干员 / 远程位 / 新手 / 快速复活 | 4★ |

## 连接事件

- 09:30:32 Connected

## 本机日志摘要：maa_auto

```text
[09:25:27][INFO][maa_auto] 运行开始：2026-12-05-0925（pid 21176）
[09:25:27][INFO][maa_auto] 已注册控制台事件处理函数
[09:25:30][INFO][maa_auto.mumu] MuMu 实例 0 未启动（{'android_version': '12.0', 'created_timestamp': 1751432929117725, 'disk_size_bytes': 63513347306, 'error_code': 0, 'hyperv_enabled': False, 'index': '0', 'info_source': 'local', 'is_android_started': False, 'is_main': False, 'is_process_started': False,…
[09:25:33][INFO][maa_auto.mumu] launch 返回 0: {
  "errcode": 0,
  "errmsg": ""
}
[09:30:31][WARNING][maa_auto.resource] MaaResource 更新失败：fatal: unable to access 'https://github.com/MaaAssistantArknights/MaaResource.git/': TLS connect error: error:0A000126:SSL routines::unexpected eof while reading
[09:30:32][INFO][maa_auto.runner] 资源加载：maa: ok；MaaResource: ok；ota: ok
[09:30:34][INFO][maa_auto.runner] 开始：开始唤醒
[09:31:33][INFO][maa_auto.runner] 完成：开始唤醒
[09:31:34][INFO][maa_auto.runner] 开始：库存识别
[09:31:44][INFO][maa_auto.runner] 完成：库存识别
[09:31:45][INFO][maa_auto] 选关：DS-8（有开放中的活动关：DS-8（星星不愿入睡·类凝结核 433）、DS-7（星星不愿入睡·凝胶 526）、DS-6（星星不愿入睡·酮凝集组 521）；DS-8 的掉落 类凝结核 库存最少（433））；无人机：Money
[09:31:45][INFO][maa_auto.runner] 开始：自动公招
[09:32:29][INFO][maa_auto.runner] 完成：自动公招
[09:32:29][INFO][maa_auto.runner] 开始：基建换班（无人机 Money）
```

## 本机日志摘要：asst.log 任务链事件

```text
09:30:34 TaskChainStart StartUp #1
09:31:33 TaskChainCompleted StartUp #1
09:31:33 AllTasksCompleted StartUp #1
09:31:34 TaskChainStart Depot #2
09:31:44 TaskChainCompleted Depot #2
09:31:44 AllTasksCompleted Depot #2
09:31:45 TaskChainStart Recruit #3
09:32:29 TaskChainCompleted Recruit #3
09:32:29 TaskChainStart Infrast #4
（本进程在 asst.log 里最后一行写于 2026-12-05 09:39:14）
```

## 截图

（首页左侧的昵称与 UID 已涂黑）

**09:31:33 开始唤醒完成时的画面**

![开始唤醒完成时的画面](01.jpg)
