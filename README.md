# FileCodeBox - Cloudflare Workers 版本

> **🔗 相关项目**: [📦 R2存储版本](https://github.com/xingqi6/filecodebox-cloudflare) | [💾 WebDAV存储版本](https://github.com/xingqi6/filecodebox-cloudflare-webdav)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Deploy](https://github.com/username/repo/workflows/Deploy%20to%20Cloudflare%20Workers/badge.svg)](https://github.com/username/repo/actions)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-orange)](https://workers.cloudflare.com/)
[![WebDAV](https://img.shields.io/badge/Storage-WebDAV-blue)](https://en.wikipedia.org/wiki/WebDAV)

基于 Cloudflare Workers 的匿名文件快递柜，支持文件和文本的临时分享。

> **📝 版本说明**: 当前为 v1.0.0，基于 Hono 框架构建，支持 WebDAV 存储后端
> 
> **⚡ 快速开始**: [📋 GitHub 配置完整清单](#-github-配置完整清单) | [🚀 部署步骤](#-快速开始)

## 📸 项目演示

> **提示**: 建议添加项目界面截图或演示 GIF，让用户直观了解功能
> 
> 可以包含：
> - 主界面截图
> - 文件上传流程
> - 文件下载界面
> - 移动端适配效果

## ✨ 核心特性

### 📦 文件分享
- **多格式支持**: 支持任意格式文件和纯文本分享
- **大小限制**: 文件最大 90MB，文本最大 5MB（可配置）
- **安全传输**: 基于 HTTPS 加密传输

### 🔐 安全机制
- **6位提取码**: 随机生成的数字提取码，简单易记
- **过期控制**: 支持分钟/小时/天/永久四种过期设置
- **永久保存**: 需要密码验证的永久保存功能
- **验证码保护**: 可选的数学验证码，防止恶意刷上传

### 🚀 技术优势
- **边缘计算**: 基于 Cloudflare Workers，全球加速
- **WebDAV 存储**: 灵活的存储后端，支持多种服务商
- **响应式设计**: 完美适配桌面端和移动端
- **自动清理**: 定时清理过期文件，节省存储空间

### 🛡️ 安全防护
- **速率限制**: 多维度的 API 调用频率限制
- **恶意防护**: 验证码机制防止恶意刷上传
- **数据加密**: 敏感配置通过 Secrets 加密存储

## 📋 前置要求

1. **Cloudflare 账号**
   - 免费账号即可
   - 需要获取 API Token 和 Account ID
   - 📋 [详细获取步骤](#2️⃣-获取-cloudflare-凭证)

2. **WebDAV 存储服务**
   - 可以使用 TeraCloud、坚果云、Nextcloud 等
   - 需要 WebDAV 地址、用户名和密码

3. **GitHub 账号**（用于 GitHub Actions 自动部署）

## 🚀 快速开始

### 1️⃣ Fork 本仓库

点击右上角的 Fork 按钮，将仓库复制到你的 GitHub 账号下。

### 2️⃣ 获取 Cloudflare 凭证

> **🔗 重要链接**: 
> - [Cloudflare Dashboard](https://dash.cloudflare.com) 
> - [API Tokens 管理页面](https://dash.cloudflare.com/profile/api-tokens)

#### 📋 获取 Account ID (账户ID)

**步骤详解：**

1. **登录 Cloudflare**
   - 访问：https://dash.cloudflare.com
   - 使用您的 Cloudflare 账号登录

2. **查找 Account ID**
   - 登录后在 Dashboard 主页面
   - 在页面**右侧边栏**找到 "Account ID" 
   - 格式类似：`abc123def456ghi789jkl012`
   - 点击复制按钮或手动选择复制

3. **保存备用**
   - 将 Account ID 保存到安全位置
   - 稍后需要填入 GitHub Secrets

> **💡 提示**: Account ID 是公开信息，不是敏感数据，但请妥善保管

#### 🔑 获取 API Token (API令牌)

**步骤详解：**

1. **进入 API Token 管理页面**
   - 直接访问：https://dash.cloudflare.com/profile/api-tokens
   - 或从 Dashboard 右上角头像 → "My Profile" → "API Tokens" 标签

2. **创建新的 API Token**
   - 点击蓝色的 **"Create Token"** 按钮

3. **选择权限模板**
   
   **方法一：使用预设模板（推荐）**
   - 找到 **"Edit Cloudflare Workers"** 模板
   - 点击该模板右侧的 **"Use template"** 按钮
   - 系统会自动配置所需权限

   **方法二：自定义权限**
   - 点击 **"Custom token"**
   - 手动配置以下权限：
     ```
     Account - Cloudflare Workers:Edit
     Account - Workers KV Storage:Edit
     Zone - Zone Settings:Read
     Zone - Zone:Read
     ```

4. **配置 Token 详情**
   - **Token name**: 填写描述性名称，如 `FileCodeBox-Deploy`
   - **Account resources**: 选择 `Include - All accounts`
   - **Zone resources**: 选择 `Include - All zones` (如果有域名)
   - **Client IP filtering**: 可选，建议留空
   - **TTL**: 建议选择较长时间或 `Never expires`

5. **创建并保存 Token**
   - 点击 **"Continue to summary"** 检查配置
   - 确认无误后点击 **"Create Token"**
   - **⚠️ 重要**: Token 只显示一次，立即复制保存！
   - 格式类似：`1234567890abcdef1234567890abcdef12345678`

6. **测试 Token（可选）**
   - 页面会显示测试命令，可以验证 Token 是否有效
   - 或直接进行下一步部署测试

> **🔒 安全提醒**: 
> - API Token 是高度敏感信息，请妥善保管
> - 不要在公开场所分享或提交到代码仓库
> - 如果泄露，请立即在 Cloudflare 中删除并重新创建

#### ✅ 获取完成检查

确认您已获得以下两个值：
- [ ] **Account ID**: `abc123def456ghi789jkl012` (32位字符)
- [ ] **API Token**: `1234567890abcdef1234567890abcdef12345678` (40位字符)

> **下一步**: 将这两个值分别填入 GitHub Secrets 中的 `CLOUDFLARE_ACCOUNT_ID` 和 `CLOUDFLARE_API_TOKEN`

### 3️⃣ 准备 WebDAV 存储

#### 推荐服务商

| 服务商 | 免费容量 | 地区 | WebDAV 地址格式 | 注册地址 | 备注 |
|--------|----------|------|-----------------|----------|------|
| **TeraCloud** | 10GB | 🇯🇵 日本 | `https://[用户名].teracloud.jp/dav/` | [teracloud.jp](https://teracloud.jp) | 注册即可使用 |
| **坚果云** | 1GB/月上传 | 🇨🇳 中国 | `https://dav.jianguoyun.com/dav/` | [jianguoyun.com](https://www.jianguoyun.com) | 需在设置中开启 WebDAV |
| **Nextcloud** | 自定义 | 🌐 自建 | `https://域名/remote.php/dav/files/用户名/` | - | 需要自建服务器 |

> **💡 推荐指数**：TeraCloud > 坚果云 > Nextcloud（按易用性排序）

### 4️⃣ 配置 GitHub 变量

## 📋 GitHub 配置完整清单

> **⚠️ 重要提醒**: 请按照此清单逐一配置，避免遗漏导致部署失败

### 🔐 必需配置 (Secrets)

进入仓库 `Settings` → `Secrets and variables` → `Actions` → `Secrets` 标签页：

| 🔑 变量名 | 📝 说明 | 🌟 重要性 | 📋 示例值 | 💡 获取方式 |
|----------|---------|----------|-----------|-----------|
| `CLOUDFLARE_API_TOKEN` | Cloudflare API 令牌 | **必需** | `1234567890abcdef...` | [📋 详细步骤](#-获取-api-token-api令牌) \| [直达链接](https://dash.cloudflare.com/profile/api-tokens) |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare 账户 ID | **必需** | `abc123def456ghi789` | [📋 详细步骤](#-获取-account-id-账户id) \| [直达链接](https://dash.cloudflare.com) |
| `WEBDAV_PASSWORD` | WebDAV 服务密码 | **必需** | `your_webdav_password` | WebDAV 服务商提供 |
| `PERMANENT_PASSWORD` | 永久保存功能密码 | 可选 | `123456` | 自定义设置，默认 123456 |

### 🌐 必需配置 (Variables)

进入仓库 `Settings` → `Secrets and variables` → `Actions` → `Variables` 标签页：

| 🔧 变量名 | 📝 说明 | 🌟 重要性 | 📋 示例值 | 💡 获取方式 |
|----------|---------|----------|-----------|-----------|
| `WEBDAV_URL` | WebDAV 服务地址 | **必需** | `https://zeze.teracloud.jp/dav/` | 见下方服务商配置 |
| `WEBDAV_USERNAME` | WebDAV 用户名 | **必需** | `your_username` | WebDAV 服务商提供 |

### ⚙️ 可选配置 (Variables)

以下变量为可选配置，不设置将使用默认值：

| 🎛️ 变量名 | 📝 说明 | 📋 默认值 | 📋 推荐值 | 💡 说明 |
|----------|---------|----------|-----------|---------|
| `ENABLE_CAPTCHA` | 验证码功能开关 | `false` | `true` | 防止恶意刷上传 |
| `MAX_FILE_SIZE` | 文件大小限制(MB) | `90` | `50-100` | 根据存储空间调整 |
| `MAX_TEXT_SIZE` | 文本大小限制(MB) | `5` | `1-10` | 纯文本内容限制 |
| `QR_API` | 二维码生成服务 | `https://api.qrserver.com/v1/create-qr-code/` | 保持默认 | 可自定义 API |
| `NOTICE_TTL_HOURS` | 首次声明弹窗间隔 | `24` | `24-72` | 小时为单位 |
| `UPLOAD_FILE_RPM` | 文件上传速率限制 | `10` | `5-20` | 次/分钟 |
| `UPLOAD_TEXT_RPM` | 文本上传速率限制 | `20` | `10-30` | 次/分钟 |
| `VERIFY_PERM_RPM` | 永久验证速率限制 | `20` | `10-30` | 次/分钟 |
| `GET_INFO_RPM` | 获取信息速率限制 | `120` | `60-200` | 次/分钟 |
| `DOWNLOAD_RPM` | 下载速率限制 | `60` | `30-100` | 次/分钟 |

---

## ✅ 配置检查清单

**部署前请确认以下项目已完成：**

- [ ] **Cloudflare Secrets** (2项必需)
  - [ ] `CLOUDFLARE_API_TOKEN` ✅
  - [ ] `CLOUDFLARE_ACCOUNT_ID` ✅

- [ ] **WebDAV Secrets** (1项必需 + 1项可选)
  - [ ] `WEBDAV_PASSWORD` ✅
  - [ ] `PERMANENT_PASSWORD` (可选，默认 123456)

- [ ] **WebDAV Variables** (2项必需)
  - [ ] `WEBDAV_URL` ✅
  - [ ] `WEBDAV_USERNAME` ✅

- [ ] **功能配置** (可选，按需设置)
  - [ ] `ENABLE_CAPTCHA` (推荐设为 true)
  - [ ] 其他性能参数 (按需调整)

> **💡 配置提示**: 
> - **Secrets** 用于敏感信息（密码、令牌）
> - **Variables** 用于非敏感配置（URL、用户名、开关）
> - 必需配置缺失会导致部署失败
> - 可选配置不设置会使用默认值

### 5️⃣ 触发部署

有两种方式触发部署：

#### 方法一：推送代码
```bash
git commit --allow-empty -m "Trigger deployment"
git push
```

#### 方法二：手动触发
1. 进入仓库的 `Actions` 标签
2. 选择 "Deploy to Cloudflare Workers"
3. 点击 "Run workflow"

### 6️⃣ 查看部署结果

1. 部署完成后，访问 [Cloudflare Workers Dashboard](https://dash.cloudflare.com/?to=/:account/workers)
2. 找到名为 `filecodebox` 的 Worker
3. 点击查看部署的 URL（如：`https://filecodebox.your-subdomain.workers.dev`）

## ⚙️ 可选配置

### 🔐 验证码功能

为防止恶意刷上传，本项目支持验证码功能。通过环境变量控制开启/关闭：

#### 通过 GitHub Variables 配置（推荐）

1. 进入仓库的 `Settings` → `Secrets and variables` → `Actions`
2. 在 `Variables` 标签页中添加：
   - **变量名**：`ENABLE_CAPTCHA`
   - **值**：`true`（开启）或 `false`（关闭，默认）

#### 通过 wrangler.toml 配置

```toml
[vars]
ENABLE_CAPTCHA = "true"   # 开启验证码功能
# 或
ENABLE_CAPTCHA = "false"  # 关闭验证码功能（默认）
```

#### 验证码功能说明

- **关闭状态**：用户点击"生成提取码"直接提交
- **开启状态**：用户点击"生成提取码" → 弹出数学验证码 → 输入正确答案 → 提交成功
- **验证码类型**：简单的数学运算（加法、减法、乘法）
- **安全机制**：验证码5分钟自动过期，使用后立即删除

### 🎛️ 环境变量配置

> **📋 完整配置清单**: 请参考 [GitHub 配置完整清单](#-github-配置完整清单) 确保所有变量正确配置

本项目支持通过 GitHub Variables 和 `wrangler.toml` 两种方式配置环境变量。

#### 配置优先级

**GitHub Variables > wrangler.toml 默认值**

推荐使用 GitHub Variables 进行配置，这样可以在不修改代码的情况下调整参数。

#### 通过 GitHub Variables 配置（推荐）

在仓库的 `Settings` → `Secrets and variables` → `Actions` → `Variables` 标签页中添加：

| 变量名 | 说明 | 默认值 | 示例值 |
|--------|------|--------|--------|
| `ENABLE_CAPTCHA` | 验证码功能开关 | `false` | `true` |
| `MAX_FILE_SIZE` | 文件大小限制（MB） | `90` | `100` |
| `MAX_TEXT_SIZE` | 文本大小限制（MB） | `5` | `10` |
| `QR_API` | 二维码生成服务 | `https://api.qrserver.com/v1/create-qr-code/` | 自定义API |
| `NOTICE_TTL_HOURS` | 首次声明弹窗间隔（小时） | `24` | `48` |
| `UPLOAD_FILE_RPM` | 上传文件速率限制（次/分钟） | `10` | `20` |
| `UPLOAD_TEXT_RPM` | 上传文本速率限制（次/分钟） | `20` | `30` |
| `VERIFY_PERM_RPM` | 验证密码速率限制（次/分钟） | `20` | `10` |
| `GET_INFO_RPM` | 获取信息速率限制（次/分钟） | `120` | `200` |
| `DOWNLOAD_RPM` | 下载速率限制（次/分钟） | `60` | `100` |

#### 通过 wrangler.toml 配置

如果不在 GitHub Variables 中设置，将使用 `wrangler.toml` 中的默认值：

```toml
[vars]
# 文件大小限制（MB 或字节）
MAX_FILE_SIZE = "90"              # 默认 90MB
MAX_TEXT_SIZE = "5"               # 默认 5MB

# 二维码生成服务
QR_API = "https://api.qrserver.com/v1/create-qr-code/"

# 首次声明弹窗间隔（小时）
NOTICE_TTL_HOURS = "24"           # 默认 24 小时

# 速率限制（每分钟请求数）
UPLOAD_FILE_RPM = "10"            # 上传文件限制
UPLOAD_TEXT_RPM = "20"            # 上传文本限制
VERIFY_PERM_RPM = "20"            # 验证密码限制
GET_INFO_RPM = "120"              # 获取信息限制
DOWNLOAD_RPM = "60"               # 下载限制

# 验证码功能开关（防止恶意刷上传）
ENABLE_CAPTCHA = "false"          # 默认关闭，设置为 "true" 开启
```

#### 配置说明

- **GitHub Variables 优先**：如果在 GitHub Variables 中设置了某个变量，将覆盖 `wrangler.toml` 中的默认值
- **动态生效**：通过 GitHub Variables 设置的值在下次部署时自动生效
- **无需修改代码**：使用 GitHub Variables 可以在不修改 `wrangler.toml` 的情况下调整配置

### 自动清理任务

系统会自动清理过期文件，清理频率在 `wrangler.toml` 中配置：

```toml
[triggers]
crons = ["*/5 * * * *"]  # 每5分钟运行一次
```

可以修改为其他 Cron 表达式，例如：
- `0 * * * *` - 每小时运行一次
- `0 0 * * *` - 每天凌晨运行一次

## 🔧 本地开发

### 安装依赖
```bash
npm install
```

### 本地运行
```bash
npm run dev
```

### 部署到 Cloudflare
```bash
npm run deploy
```

## 📝 使用说明

### 发送文件
1. 选择"发文件"标签
2. 上传文件或输入文本
3. 设置过期时间
4. 点击"生成提取码"
5. 保存6位数字提取码

### 接收文件
1. 选择"取文件"标签
2. 输入6位数字提取码
3. 查看或下载文件

### 永久保存
- 选择"永久"选项需要输入密码
- 默认密码：`123456`
- 可通过 `PERMANENT_PASSWORD` Secret 自定义

## 🛡️ 安全性

- ✅ 内置速率限制，防止滥用
- ✅ 自动清理过期文件
- ✅ WebDAV 密码通过 Secrets 加密存储
- ✅ 支持自定义永久保存密码
- ✅ 可选验证码功能，防止恶意刷上传
- ⚠️ 建议定期更换 API Token 和密码

## 🐛 故障排除

> **🔧 配置检查**: 部署失败？请先对照 [📋 配置检查清单](#-配置检查清单) 确认所有必需变量已正确设置

<details>
<summary><strong>🚀 部署相关问题</strong></summary>

**Q: GitHub Actions 部署失败？**
- ✅ 检查必需的 Secrets 是否正确配置：`CLOUDFLARE_API_TOKEN`、`CLOUDFLARE_ACCOUNT_ID`、`WEBDAV_PASSWORD`
- ✅ 确认 API Token 权限包含：Workers KV Storage - Edit、Workers Scripts - Edit
- ✅ 查看 Actions 日志中的具体错误信息
- ✅ 对照 [配置检查清单](#-配置检查清单) 逐项确认

**Q: Cloudflare API Token 权限不足？**
- ✅ 重新创建 Token，使用 "Edit Cloudflare Workers" 模板
- ✅ 或手动配置权限：`Workers:Edit` + `Workers KV Storage:Edit`
- ✅ 确认 Token 未过期且格式正确（40位字符）
- ✅ 参考 [详细获取步骤](#-获取-api-token-api令牌)

**Q: Account ID 格式错误？**
- ✅ Account ID 应为32位字符，格式如：`abc123def456ghi789jkl012`
- ✅ 在 [Cloudflare Dashboard](https://dash.cloudflare.com) 右侧边栏查找
- ✅ 不要与 Zone ID 混淆

**Q: KV 命名空间创建失败？**
- ✅ 部署脚本会自动创建，通常无需手动干预
- ✅ 如果持续失败，可手动在 Cloudflare Dashboard 创建后填写 ID

</details>

<details>
<summary><strong>🌐 WebDAV 连接问题</strong></summary>

**Q: WebDAV 连接失败？**
- ✅ 检查 WebDAV 地址格式：确保以 `/dav/` 结尾
- ✅ 验证用户名密码：在 WebDAV 服务商后台确认凭据
- ✅ 测试网络连通性：确保 WebDAV 服务正常运行

**Q: 坚果云 WebDAV 无法使用？**
- ✅ 需要在坚果云设置中手动开启 WebDAV 功能
- ✅ 使用应用密码而非登录密码

</details>

<details>
<summary><strong>📁 文件操作问题</strong></summary>

**Q: 文件上传失败？**
- ✅ 检查文件大小：默认限制 90MB，可通过环境变量调整
- ✅ 确认存储空间：WebDAV 服务商是否有足够空间
- ✅ 查看浏览器控制台：获取详细错误信息

**Q: 文件下载缓慢？**
- ✅ WebDAV 服务商的网络质量影响下载速度
- ✅ 建议选择地理位置较近的服务商

</details>

<details>
<summary><strong>⚙️ 配置相关问题</strong></summary>

**Q: 验证码功能不生效？**
- ✅ 确认 `ENABLE_CAPTCHA` 变量设置为 `true`
- ✅ 重新部署以使配置生效

**Q: 永久保存密码忘记？**
- ✅ 默认密码为 `123456`
- ✅ 可通过 `PERMANENT_PASSWORD` Secret 重新设置

</details>

## 📄 许可证

MIT License

## 🙏 致谢

- [Hono](https://hono.dev/) - Web 框架
- [Cloudflare Workers](https://workers.cloudflare.com/) - 边缘计算平台
- [FileCodeBox](https://github.com/vastsa/FileCodeBox) - 原始项目灵感

## 📈 项目统计

- **技术栈**: Hono + Cloudflare Workers + WebDAV
- **支持的 WebDAV 服务商**: TeraCloud、坚果云、Nextcloud 等
- **部署方式**: GitHub Actions 自动部署
- **许可证**: MIT License

## 📋 更新日志

### v1.0.0 (当前版本)
- ✅ 基础文件和文本分享功能
- ✅ WebDAV 存储后端支持
- ✅ 验证码防护机制
- ✅ 自动化部署流程
- ✅ 响应式 UI 设计

> 📝 **版本规划**: 后续版本将增加更多存储后端支持、UI 优化等功能

## 📮 反馈与贡献

欢迎提交 Issue 和 Pull Request！

- 🐛 [报告 Bug](../../issues/new?template=bug_report.md)
- 💡 [功能建议](../../issues/new?template=feature_request.md)
- 📖 [改进文档](../../issues/new?template=documentation.md)

---

## ⚠️ 免责声明

- 请遵守当地法律法规，不要上传违法内容
- 建议定期备份重要文件，本项目不承担数据丢失责任
- 免费版 Cloudflare Workers 有请求限制，请合理使用
- WebDAV 服务商的稳定性和安全性由服务商负责
