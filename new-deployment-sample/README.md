# 海外 Azure 云项目实施指南

一份面向**汽车 / 制造行业出海客户**与**微软及合作伙伴实施团队**的通用 Azure 落地指南，
基于真实海外（中东 / 欧洲 / 东南亚）Azure 项目实施经验，经**完全匿名化**重述而成。

纯静态 HTML/CSS 站点，无需构建，可直接作为 **GitHub Pages** 发布。

## 内容结构

| 章节 | 主题 |
|------|------|
| 首页 | 指南概览、读者对象、使用说明、实施总览 |
| 01 | 项目规划与组织治理（区域选择、团队角色、分阶段路线） |
| 02 | 订阅与身份（多订阅设计、Entra ID、RBAC、自定义角色） |
| 03 | 网络架构（Hub-Spoke、网段规划、ExpressRoute） |
| 04 | DNS 设计（Private DNS Zone 共享、unbound 转发、多区域） |
| 05 | 资源与容量规划（VM 选型、OS、Quota、中间件、折扣 SKU） |
| 06 | 存储设计（Blob 概念、AzCopy、迁移） · 子页：Blob SDK 集成 |
| 07 | 云安全（最小权限、管理组治理、Group RBAC、PIM、条件访问） |
| 08 | 部署执行与 IaC（Terraform、决策日志、命名/Tag 规范） |
| 09 | 运维与故障排查（关机计费、磁盘、Bastion、AKS） · 子页：虚拟机深度故障排查 |

链接深度 ≤ 2 层；每页可独立打开，导航一致。

## 本地预览

```bash
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 发布到 GitHub Pages

1. 将本目录内容推送到 GitHub 仓库。
2. 仓库 **Settings → Pages**。
3. **Source** 选择 `Deploy from a branch`，Branch 选 `main`（或你的目标分支）与对应目录（根目录或 `/docs`）。
4. 保存后等待数分钟，即可通过 `https://<user>.github.io/<repo>/` 访问。

> 已包含 `.nojekyll`，确保 GitHub Pages 不经 Jekyll 处理直接发布静态文件；
> 所有内部链接均为相对路径，文件名全小写，兼容 GitHub Pages。

## 匿名化与免责声明

本指南中的公司、产品、人员、订阅 ID、公网 IP、租户 ID、内部链接等敏感信息
**均已脱敏或替换为占位符**（示例公司采用微软标准虚构公司 *Contoso*）。

文档为**通用实施模板**，示例的订阅、网段、机型、命名等需结合实际环境验证；
Azure 能力、配额与计费请以**官方文档与商务约定**为准。

---

© 海外 Azure 云项目实施指南 · 架构师实践沉淀 · 仅供实施参考
