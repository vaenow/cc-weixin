# 多租户（多微信账号）使用指南

通过 `WX` 环境变量，同一台机器可以同时运行多个微信 Bot 账号，每个账号完全隔离。

## 原理

每个账号通过一个 **alias**（别名）区分，例如 `zxx`、`lw`。alias 决定了：

| 项目 | 默认（无 alias） | 有 alias（如 `zxx`） |
|------|------------------|---------------------|
| Channel 名称 | `weixin` | `weixin-zxx` |
| 状态目录 | `~/.claude/channels/weixin/` | `~/.claude/channels/weixin-zxx/` |
| MCP Server 名称 | `weixin` | `weixin-zxx` |
| 环境变量 | 无 | `WX=zxx` |

每个实例拥有独立的 `account.json`、`access.json`、`cursor.txt`、`pending-pairings.json`。

## 添加账号

### 1. 登录第一个账号

```bash
cd ~/.claude/plugins/cache/cc-weixin/weixin/0.1.0
bun src/cli-login.ts zxx
```

终端会显示二维码，用第一个微信号扫码确认。登录成功后自动注册 MCP Server `weixin-zxx`。

### 2. 登录第二个账号

```bash
bun src/cli-login.ts lw
```

用第二个微信号扫码。登录成功后自动注册 MCP Server `weixin-lw`。

### 3. 验证账号状态

```bash
# 查看账号信息
cat ~/.claude/channels/weixin-zxx/account.json
cat ~/.claude/channels/weixin-lw/account.json

# 查看白名单
cat ~/.claude/channels/weixin-zxx/access.json
cat ~/.claude/channels/weixin-lw/access.json
```

## 启动

### 启动单个账号

```bash
claude --dangerously-skip-permissions --dangerously-load-development-channels server:weixin-zxx
```

### 同时启动多个账号

```bash
claude --dangerously-skip-permissions --dangerously-load-development-channels server:weixin-zxx server:weixin-lw
```

### 不使用多租户（原始模式）

```bash
# 无 alias，使用默认的 weixin channel
claude --dangerously-load-development-channels plugin:weixin@cc-weixin
```

## 配对新用户

每个账号的白名单独立管理。当新用户发消息时，会收到 6 位配对码。

### 通过 skill 配对

```bash
# 在对应 channel 的会话中执行
/weixin:access pair 123456
```

### 手动配对（指定账号）

```bash
cd ~/.claude/plugins/marketplaces/cc-weixin/plugins/weixin
WX=zxx bun -e "
import { confirmPairing } from './src/pairing.ts';
const result = confirmPairing('123456');
console.log(result ? 'Paired: ' + result : 'Invalid or expired');
"
```

### 查看白名单

```bash
WX=zxx bun -e "
import { loadAccessConfig } from './src/pairing.ts';
console.log(JSON.stringify(loadAccessConfig(), null, 2));
"
```

## 管理账号

### 清除某个账号

```bash
bun src/cli-login.ts zxx clear
```

### 重新登录某个账号

```bash
bun src/cli-login.ts zxx
```

会先清除旧凭证，然后重新走扫码流程。

### 移除 MCP Server 注册

```bash
claude mcp remove weixin-zxx --scope user
claude mcp remove weixin-lw --scope user
```

## 目录结构

```
~/.claude/channels/
├── weixin/              # 默认账号（无 alias）
│   ├── account.json
│   ├── access.json
│   ├── cursor.txt
│   └── pending-pairings.json
├── weixin-zxx/          # zxx 账号
│   ├── account.json
│   ├── access.json
│   ├── cursor.txt
│   └── pending-pairings.json
└── weixin-lw/           # lw 账号
    ├── account.json
    ├── access.json
    ├── cursor.txt
    └── pending-pairings.json
```

## 注意事项

- 每个账号需要独立扫码登录，不能共用 token
- `marketplaces` 和 `cache` 两个目录的插件代码需要保持同步
- 账号之间完全隔离，一个账号的 session 过期不影响另一个
- 无 alias 时行为与原版完全一致，向后兼容
