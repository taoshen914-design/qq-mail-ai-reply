# qq-mail-ai-reply

个人 QQ 邮箱 AI 自动回复：用 QQ 邮箱官方 IMAP/SMTP 收发信，用 Gemini API
（免费档即可）生成回复。**安全合规优先，默认不发信**：dry-run 预览、
白名单才回、限额冷却、如实署名 AI。

> AI auto-reply for one personal QQ mailbox via official IMAP/SMTP and the
> Gemini API. Dry-run by default, allowlist-only, rate-capped, honestly
> signed as AI. Python standard library only. English summary at the bottom.

## 它做什么，不做什么

做：

- 定时扫一遍收件箱未读邮件，只回复**白名单里的完整邮箱地址**；
- 跳过系统/no-reply 发件人、批量/邮件列表邮件、自己发的邮件；
- 每人 24 小时冷却（可调）、每天最多 10 封（可调，上限钳制 50）、
  单次运行最多 3 封；同一封邮件（Message-ID）只回一次；
- 回复是纯文本，带 `Auto-Submitted: auto-replied` 头防自动回复互相触发，
  落款如实写明「本邮件由 AI（模型名）自动回复」；
- 登录失败、限流（429）、发送失败时**整轮立刻停止，不重试**。

不做：

- 不爬 QQ 邮箱网页、不模拟登录、不绕过任何验证；
- 不群发、不营销、不给陌生人回信（白名单外一律不回）；
- 不用 QQ 密码，只用官方授权码；不做任何反检测/规避风控的把戏。

## 安全与合规说明（请先读）

这个项目的设计目标是**把账号风险降到最低，但风险不可能为零**：

1. **走官方通道**：IMAP（imap.qq.com:993）和 SMTP（smtp.qq.com:465）
   是腾讯官方为第三方客户端提供的服务，用的是官方授权码机制，
   不是破解或绕过。但腾讯的规则和风控策略会变，自动化收发行为
   始终可能被判定异常，极端情况下可能被限流、要求验证，
   甚至限制邮箱功能。**没有任何工具能保证「绝不封号」**，
   谁这样承诺谁在骗你。
2. **行为克制**：白名单、冷却、每日上限、出错即停，都是为了让行为
   接近真人低频使用。不要把上限调大、不要缩短调度间隔到分钟级连跑，
   那正是触发风控的用法。
3. **授权码等于邮箱钥匙**：只放在本机 `.env` 里，不要提交 Git、
   不要发给任何人（包括 AI 助手）。怀疑泄露时在 QQ 邮箱设置里
   关闭 IMAP/SMTP 服务即可让授权码失效，再重新生成。
4. **邮件内容会发给 Google**：生成回复时，来信主题和正文（截断后）
   会发送到 Gemini API。敏感邮件不要让它自动回复；白名单只放
   你信任、且内容不敏感的联系人。免费档的额度、数据使用政策
   以 Google AI Studio / Gemini API 条款为准。
5. **AI 会说错话**：回复内容未经你审阅就发出。落款已声明 AI 自动
   回复，但责任仍在邮箱主人。涉及钱、账号、承诺的事，
   提示词已要求它请对方等你本人处理，但不能保证万无一失。
6. **收到腾讯任何安全提醒就停**：先停掉定时任务，确认账号正常
   再决定是否继续。

## 准备工作（你自己做，不要把密钥给任何人）

### 1. 开启 QQ 邮箱 IMAP/SMTP 并拿授权码

1. 电脑浏览器登录 QQ 邮箱网页版（mail.qq.com）；
2. 「设置」→「账户」→ 找到「POP3/IMAP/SMTP/Exchange/CardDAV/CalDAV服务」；
3. 开启「IMAP/SMTP服务」，按提示完成安全验证（短信/扫码）；
4. 页面会生成一串**授权码**，复制保存好。它只显示一次，
   丢了就重新生成。授权码不是 QQ 密码，不要混用。

（菜单名称随版本可能略有不同，以页面实际显示为准。）

### 2. 拿 Gemini 免费密钥

到 Google AI Studio（aistudio.google.com/apikey）创建 API 密钥，
免费档不用绑卡。密钥同样只填进本机 `.env`。

### 3. 配置

需要 Python 3.10+，零第三方依赖。

```bash
git clone <仓库地址>
cd qq-mail-ai-reply
cp .env.example .env
# 编辑 .env：填邮箱、授权码、Gemini 密钥、白名单
chmod 600 .env   # 只有自己能读
```

白名单示例：`ALLOWLIST=friend@example.com,family@example.com`
只接受完整地址，不接受 `@example.com` 这种整域名——防误回陌生人。
**留空 = 谁都不回**，这是安全默认。

建议同时设置 `START_AFTER` 为启用时刻，避免积压的旧未读被回复。

## 运行

先预览（默认就是 dry-run，不发送、不标已读、不写状态）：

```bash
python3 qq_mail_ai_reply.py
```

看输出：会列出每封未读邮件是跳过（及原因）还是会回复，并打印回复草稿。
确认无误后，用另一个白名单邮箱给自己发一封测试邮件，再真正发送一轮：

```bash
python3 qq_mail_ai_reply.py --live
```

### 定时运行

脚本是「跑一次扫一遍」的设计，定时交给系统。间隔建议 **15–30 分钟**，
不要更密；夜间可以不跑。Linux/macOS cron 示例（每 20 分钟）：

```cron
*/20 * * * * cd /path/to/qq-mail-ai-reply && /usr/bin/python3 qq_mail_ai_reply.py --live >> reply.log 2>&1
```

Windows 用「任务计划程序」建一个每 20 分钟运行
`python qq_mail_ai_reply.py --live` 的任务，起始目录设为项目文件夹。

程序带运行锁，两个实例同时跑时后一个会直接退出，不会重复回复。

## 配置一览

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `QQ_MAIL_ADDRESS` | （必填） | QQ 邮箱地址 |
| `QQ_MAIL_AUTH_CODE` | （必填） | 授权码，不是 QQ 密码 |
| `GEMINI_API_KEY` | （必填） | AI Studio 免费密钥 |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` | 模型名；Lite 更省额度 |
| `MODEL_DISPLAY_NAME` | `Gemini 3.5 Flash-Lite` | 落款里如实写的模型名 |
| `ALLOWLIST` | 空（谁都不回） | 完整邮箱地址，逗号分隔 |
| `DRY_RUN` | `true` | 只预览；`--live` 可单次覆盖 |
| `DAILY_CAP` | `10` | 每日回复上限（钳制 1–50） |
| `MAX_PER_RUN` | `3` | 单次运行上限（钳制 1–10） |
| `PER_SENDER_COOLDOWN_HOURS` | `24` | 同一发件人冷却小时数 |
| `START_AFTER` | 空 | 只回此 ISO 时间之后的邮件 |
| `STATE_FILE` | `.qq-mail-ai-reply-state.json` | 状态文件，含发件人地址，勿提交 |

## 额度说明

- Gemini 免费档按天/分钟限流，模型不同额度不同。默认 Lite 模型、
  每日 10 封封顶，正常个人使用很难吃满；真遇到 429，程序会整轮停止，
  等额度重置（通常次日）再跑，**不要改代码连发重试**，那只会更糟。
- 如果同一把密钥还用于别处（网页提问、其他脚本），额度是共用的，
  注意互相抢占。

## 常见问题

- **IMAP/SMTP 登录失败**：多半是没开 IMAP/SMTP 服务，或把 QQ 密码
  当授权码填了。回设置页确认服务已开启、重新生成授权码。
- **草稿生成失败 429**：免费额度用完或限流，等重置；也可换 Lite 模型。
- **白名单的人没被回复**：看 dry-run 输出的原因——可能在冷却期、
  达到每日上限、邮件早于 `START_AFTER`，或已被回复过。
- **状态文件**：记录已回复的 Message-ID、每人上次回复时间、每日计数，
  含联系人邮箱地址，属于隐私文件，已在 `.gitignore` 中，不要外发。

## 测试

```bash
python3 -m unittest discover -s tests -v
```

测试全程 mock，不联网、不用真实凭据，覆盖白名单/跳过规则/冷却/上限/
防重复/dry-run 不发送/限流即停等逻辑。

## 路线图

- [ ] 回复前把草稿发给主人确认的可选模式
- [ ] 按发件人自定义提示词
- [ ] IMAP IDLE 近实时模式（评估对账号行为的影响后再做）

## English summary

Conservative AI auto-reply for a **personal** QQ mailbox. Official IMAP/SMTP
with an authorization code (never the QQ password), Gemini API for drafting.
Dry-run by default; allowlist of exact addresses only (empty = reply to
nobody); system/bulk/list mail skipped; per-sender cooldown, small daily
cap, one reply per Message-ID; any auth/rate error stops the run with no
retries; plain-text replies honestly signed as AI with the model name and
`Auto-Submitted: auto-replied` headers. No web-UI scraping, no mass sending,
no anti-detection tricks. Residual account risk cannot be zero — see the
safety section above. Python 3.10+ standard library only.

## License

MIT
