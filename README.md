# ZhuaTech EHS

## 整改验证覆盖与逾期复核 · 两期差异复核

**共用电脑交接：** 点击「结束本次核算」清除本页凭据、输入、基线和结果。接口返回 401 或 403 时也会清除。此操作不退出原业务系统；交接前请另行退出原系统并妥善处理已下载文件。

登录 [专项业务核算](/operations.html)，核算后点击「设为基线」，调整本期明细或日期，重新核算并点击「对照两期」。同一编号忽略大小写，按结论定位恶化、改善及持续异常，展开指标即可核对未验证措施数、验证覆盖%、剩余天数。支持按变化类型筛选、导出带原值和新值的 CSV。缺失不等于整改完成，改善也可能仍待复核。

登录后 POST `/api/operations-review/movement`，提交 `{"baseline":原核算输入,"current":本期核算输入}`（两份均使用 evaluate 的请求格式，整体 256 KiB 及原解析预算）。服务端独立重算，不接受外部指定结论；无审批或业务写入。页面基线只在本次会话中暂存，重新加载后清除。

**追溯录入变化：** 对照两期时，可按编号、核算变化、录入变化联合筛选。录入对照按编号匹配，数值按十进制比较，1.00 与 1 视为相同。核对日期单列，新增和缺失不推算输入差值。CSV 按当前筛选分别列出输入和输出，差值为本期减基线。指标未变化不代表原始输入相同。

## 本次升级：整改验证覆盖与逾期复核

要求验证数量不超过完成数量，对高等级未验证和逾期整改单独阻断建议放行。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

这是**只读核算**：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。

[简体中文](README.md) | [English](README.en.md)

## 环境、健康与安全管理社区源码版

作业许可、现场巡检、隐患整改、事故事件与安全分析，一套系统形成闭环。

[![Java](https://img.shields.io/badge/Java-21-277055)](backend/pom.xml) [![Vue](https://img.shields.io/badge/Vue-3-42b883)](frontend/package.json) [![MySQL](https://img.shields.io/badge/MySQL-8-4479a1)](compose.yaml) [![个人非商用](https://img.shields.io/badge/许可-个人非商用-c4862b)](LICENSE)

本项目由知华科技（上海如静知华信息科技有限公司）维护。企业级 EHS 定制、私有化部署与产品信息见[知华科技官网](https://www.zhuatech.cn/)。

### 管理者看到的安全态势

管理端围绕区域、巡检计划、隐患等级、整改时限和事件状态组织信息，减少“表格散落、责任不清、到期无人跟进”的情况。

![知华科技 EHS 安全管理驾驶舱](docs/images/ehs-safety-dashboard.png)

### 安全员的现场入口

H5 工作台适合现场使用，提供巡检任务、检查项、控制措施、隐患位置、整改责任与事件上报入口。

![知华科技 EHS 安全员 H5 工作台](docs/images/ehs-officer-h5.png)

### 功能清单

| 场景 | 能力 |
| --- | --- |
| 风险预防 | 安全区域、风险分级、控制措施、作业许可 |
| 现场执行 | 巡检计划、移动检查、异常上报、照片与记录索引 |
| 闭环整改 | 隐患分派、临时措施、整改复核、逾期预警 |
| 事件管理 | 未遂事件、事故登记、调查复盘、纠正措施 |
| 管理分析 | 巡检完成率、隐患趋势、区域负荷、整改周期 |

### 架构与启动

前后端分离：后端 Java 21 + Spring Boot + Spring Security + JPA + Flyway（包名 `cn.zhuatech.ehs`），前端 Vue 3 + Pinia + Vue Router + Vite，数据库 MySQL 8。

```bash
cd frontend
npm install
npm run dev:demo
```

浏览器打开 `http://localhost:5173`，管理端使用 `planner / Demo@2026`，安全员端使用 `operator / Demo@2026`。也可复制 `.env.example` 后执行 `docker compose up --build` 启动完整环境。所有演示人员、区域、事件和指标均为虚构数据。

### 授权声明

本工程仅允许个人学习、研究和非商业技术交流，**不得商用**。企业内部运行、生产部署、商业交付、SaaS、收费服务、咨询实施和品牌替换等用途，须提前取得上海如静知华信息科技有限公司书面授权，完整条款请阅读 [LICENSE](LICENSE)。

深度开发、行业适配或商业授权，请访问[知华科技官网](https://www.zhuatech.cn/)或通过以下微信二维码咨询：

| 微信咨询 1 | 微信咨询 2 |
| --- | --- |
| ![知华科技微信二维码 1](docs/images/zhuatech-wechat-consulting.png) | ![知华科技微信二维码 2](docs/images/zhuatech-wechat-consulting-2.png) |

关键词：EHS 系统源码、安全生产管理、隐患排查治理、事故事件管理、Java EHS、知华科技。

## 事故严重度分级

新增 `POST /api/admin/incident-severity`，综合受影响人数、医疗处置、误工、环境释放、财产损失、控制失效和重复事件计算严重度。重大事件会触发紧急响应，并返回救治、控制、报告与根因分析动作。

## 作业许可准备度

新增 `POST /api/ehs/insights/permit-to-work-readiness`。高风险作业开始前检查气体检测、上锁挂牌、人员资质、许可审批和应急预案，返回 `READY`、`PREPARE` 或 `BLOCK` 并列出缺失项，帮助现场负责人形成可追溯的开工门禁。

## 企业级事故事件结案治理

新增 `POST /api/enterprise/ehs/incident-closure-governance`，将现场遏制、证据保全、监管报告、根因、关键整改、员工沟通和有效性验证纳入结案门禁，返回 `CLOSE / REVIEW / BLOCKED`。详见 [事故结案治理说明](docs/ENTERPRISE_INCIDENT_CLOSURE.md)。
