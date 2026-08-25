# gb-539 KilnCurve 木材窑干燥优化台 - 最终验收

- 验收时间：2026-08-22（Asia/Shanghai）
- 实际端口：前端 `18539`，后端 `19539`，PostgreSQL `57539`，runtime smoke `20539`
- 实现提交：`1b2c9e6` (`feat: implement and verify timber-kiln-drying-optimizer`)
- 规模实测：功能 Go 代码 `2521` 行，功能 `.go` 文件 `41` 个，满足提示词 `2500-4200 / 24-42` 红线

## 实现审核

- 后端完成版本化窑干安全规则、树种/厚度规则目录、采样覆盖证据、质量评估、读数作废与原子更正重导。
- 安全计算只消费有效读数，计划支持冻结快照与同批次历史比较。
- 完成 RBAC、创建者不可自审、乐观并发、状态机、输入哈希/幂等键复用和审计记录。
- 前端为真实 Angular 17 standalone 应用，使用 Router、Signals 与 Angular DI；修复 JIT 构建下的 DI 白屏、异步更新不刷新、Signal Inputs 失效和移动端导航缺失。

## 构建与测试

| 检查 | 结果 |
| --- | --- |
| `go work sync` | 通过 |
| `go build ./backend/...` / `go vet ./backend/...` / `go test ./backend/...` | 通过 |
| `go test -race ./backend/...` | 通过 |
| `cd backend && go build ./... && go vet ./... && go test ./...` | 通过 |
| `npm --prefix frontend run typecheck` | 通过 |
| `npm --prefix frontend run build` | 通过；仅有主 chunk 约 `1.14 MB` 的非阻断警告 |
| `project_scale.py .` | `2521` 行 / `41` 个功能 Go 文件 |
| `runtime_smoke.py .` | 通过；`http://127.0.0.1:20539/healthz` 返回 200 |
| `docker compose config --quiet` | 通过 |
| `docker compose up -d --build` | db、backend、frontend 均 healthy |

## API 真实链路

`./scripts/api_smoke.sh` 通过，覆盖 health 200、未认证 401、登录与当前用户、窑炉/批次/读数/计划真实读写、合法迁移 200、非法迁移 409、创建者审核 403、reviewer 接受与冻结 200、历史比较 200，以及审计 RBAC 403/200。

## 内置 Browser 验收

仅使用 Codex 内置 Browser，未使用外部 Chrome。

1. 使用 `admin@kilncurve.local / admin123` 登录，认证成功后页面与 Store 数据即时刷新。
2. `/kilns` 新建 `KC-UI-01 / 界面验收窑`，列表即时出现。
3. `/lots` 新建 `KC-UI-LOT-01`，并从 `queued` 迁移到 `conditioning`，状态徽标显示“调湿”。
4. `/readings` 导入一条 `28%` 中心含水率读数，列表由 4 条更新为 5 条。
5. `/schedules` 运行仿真，计划列表即时显示 3 个版本。
6. `/audit` 显示窑炉创建、批次创建/迁移、读数导入与计划计算记录。
7. 五个页面 `/kilns`、`/lots`、`/readings`、`/schedules`、`/audit` 的标题和数据均可见。
8. `390 x 844` 下移动导航可在批次/曲线页之间切换；`clientWidth=390`、`scrollWidth=390`，无页面级横向溢出。
9. 最终桌面和移动端控制台无 error/warning，无网络阻断。

- 桌面证据：`output/browser-desktop.png`
- 移动证据：`output/browser-mobile-390.png`

## 关闭验证

验收后执行 `docker compose down -v --remove-orphans`，并确认 `timber-kiln-drying-optimizer` 相关容器、默认网络和命名卷均无残留；runtime smoke 进程已结束。

## 结论

KilnCurve 通过本轮企业级审核、红线规模检查、构建/测试、Compose、API 与内置 Browser 端到端验收。唯一非阻断项为前端主 bundle 拆分优化。
