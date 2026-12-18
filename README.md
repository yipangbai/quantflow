# QuantFlow

V1.2 的空仓库。目录按开发规范建好了，服务、调度和回测都还没写。

第一步做研究任务的事务受理：Go API、MySQL、幂等和跨租户隔离。Ray、Volcano、行情链路和 Agent 在受理闭环可测试之后再加。没有 GPU 时，训练和 vLLM 保持未测。

## 目录

| 路径 | 用途 |
|---|---|
| `cmd/api` | 受理 API |
| `cmd/bridge` | 把已受理的 run 对账成 ResearchJob |
| `cmd/operator` | 把 ResearchJob 落到 Job / RayJob |
| `cmd/ingest` `cmd/consumer` | 行情与资讯入口、落库 |
| `api/v1alpha1` | ResearchJob 类型 |
| `internal/` | 状态、目录、存储、集群适配、身份、指标 |
| `python/` | SDK、回测、快照、训练、Agent |
| `schemas/` | OpenAPI、JSON Schema、数据库迁移 |
| `deploy/` | 本地 Compose、Helm、队列与环境配置 |
| `tests/` | 集成测试和故障注入 |
| `web/` | 最小管理页 |
| `docs/` | 决策记录、运行手册、测试证据 |
