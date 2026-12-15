# AutoCraft 配方存档

Minecraft AutoCraft（自动合成）导出的历史配方快照集合。每个 `autocraft_*.json` 是某个时间点或某个主题筛选下的导出，格式见下方「格式」一节，与 [autocraft](https://github.com/xiaofuwill/autocraft) 仓库的快照一致。

## 文件一览

| 文件 | 导出时间（UTC） | recipes | alt_recipes | 说明 |
| --- | --- | ---: | ---: | --- |
| `autocraft_1785910825.json` | 2026-08-05 06:20:52 | 16 | 0 | 早期导出 |
| `autocraft_2026080721.json` | 2026-08-07 13:22:34 | 34 | 1 | 按日期命名的快照 |
| `autocraft_2026080812.json` | 2026-08-08 04:24:04 | 40 | 1 | 按日期命名的快照 |
| `autocraft_2026081222.json` | 2026-08-12 14:43:53 | 151 | 1 | 按日期命名的快照 |
| `autocraft_all_2026091015.json` | 2026-09-06 13:00:30 | 220 | 8 | 全量导出 |
| `autocraft_building_recipes2026090621.json` | 2026-09-06 13:00:30 | 53 | 0 | 建筑类配方 |
| `autocraft_create.json` | 2026-08-07 13:22:34 | 272 | 0 | Create 相关配方 |
| `autocraft_create_2026090621.json` | 2026-09-06 12:59:27 | 179 | 3 | Create 相关配方（9 月导出） |
| `autocraft_test.json` | 2026-08-20 14:30:35 | 1 | 0 | 单条测试数据 |

其他文件：

- `factory_mgmt.json`：工厂管理数据（JSON 数组）。每条包含 `name`、`inputs`、`output`、`input`、`drain`、`paused`、`fluid`、`provider`、`rules` 等字段。
- `sigils-crash.log`：SIGILS 的 CC 端崩溃日志（2026-09-27，`factory.lua:428` 报错），仅作排查留档。

> 文件名里的数字是导出时的命名/时间标记，不总与文件内的 `exported_at` 一致；以上时间与数量均以文件内容为准。例如 `autocraft_all_2026091015.json` 的 `exported_at` 是 2026-09-06。

## 格式

- `exported_at`：导出时间（Unix 毫秒时间戳）
- `recipes` / `alt_recipes` / `fluid_recipes` / `fluid_alt_recipes`：主配方、备选配方、流体配方映射
- `machine_labels`：自动合成机器（turtle）的显示名称
- 每条配方的字段：`machine_name`、`type`、`method`、`output_count`、`ingredients`
- `ingredients` 是 3×3 合成格的 9 个槽位（从左到右、从上到下），空槽写作 `"nil"`

## 使用

在 AutoCraft / SIGILS 相关工具中导入对应的 JSON 快照，或直接解析 `recipes` 使用。

## 相关仓库

- [autocraft](https://github.com/xiaofuwill/autocraft)：最近的完整导出与扁平索引
- [sigils-FFFawa](https://github.com/xiaofuwill/sigils-FFFawa)：SIGILS v4.3 独立 Web 编辑器 + WebSocket relay

## 说明

仓库只保存配方与工厂数据导出，不包含游戏模组源码；引用模组物品 ID 的版权归各模组作者所有。
