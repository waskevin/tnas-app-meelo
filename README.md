# Meelo for TerraMaster TOS

TOS 应用仓库说明：Meelo 的容器化部署与应用中心打包准备。

## 应用简介

Meelo 是一个可在自有 NAS 上运行的容器应用。

- 上游项目：https://github.com/Arthi-chaud/Meelo
- Docker 镜像：ghcr.io/arthi-chaud/meelo-front:v3.13.2（完整部署还需要 server、scanner、matcher、PostgreSQL、Meilisearch、RabbitMQ 和 transcoder）
- 项目仓库：https://github.com/waskevin/tnas-app-meelo

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 v3.13.2，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

`docker-compose.yml` 是按上游官方生产栈整理的完整示例；首次启动前请将所有 `change-me` 替换为本地随机值，并使用持久化卷。NAS x86_64 预检使用同一完整栈，入口为 `http://NAS地址:5000/`。

如应用提供 Web UI，请根据上游文档和镜像暴露端口配置 TOS 应用端口映射；不要直接复用系统保留端口。数据目录应映射到 NAS 应用数据目录，以便升级和备份。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Meelo 上游项目许可证为准。
- 本仓库仅包含 TerraMaster 应用说明与打包准备文件，不代表已提交 TerraMaster 审核。

## 相关链接

- 上游：https://github.com/Arthi-chaud/Meelo
- 镜像：https://github.com/Arthi-chaud/Meelo/pkgs/container/meelo-front


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。
