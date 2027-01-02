# 资源维护记录

记录资源的移除、迁移和待复核原因。记录中的状态只代表对应日期及验证方式，不表示持续可用性。

## 2026-10-13

### 检查范围

对修改前的 `README.md` 和 `telegram.md` 中 30 个不同的外部 URL 进行了 HTTP GET 检查：24 个返回 200，3 个返回 403，1 个返回 502，另有 1 个 TLS 异常和 1 个超时。部分页面另行核对了正文或官方说明，未进行注册、付费或真实账号登录测试。

### 已处理条目

| 资源 | 依据与处理 |
| --- | --- |
| Asian Products（`asianproducts.com`） | 两次 GET 均返回博彩介绍页面，内容与原 B2B 描述不符；移出有效资源列表。此处保留域名作为记录。 |
| Skype | [微软官方说明](https://support.microsoft.com/en-us/skype/skype-is-retiring-in-may-2025-what-you-need-to-know?ad=us&rs=en-us&ui=en-us)确认于 2025-05-05 退役；原网址已跳转到 Teams，移出有效资源列表。 |
| Awesome 徽章 | 旧 RawGit 图片仍能重定向成功；改用 [Awesome 官方徽章入口](https://github.com/sindresorhus/awesome/blob/main/awesome.md)。 |
| Twitter、LINE、KakaoTalk、邮箱验证及汇率 | 更新名称或使用对应服务的当前入口，补充用途说明。 |
| 船期查询 | 确认维运网的 HTTPS 入口可访问，移至物流分类。 |
| 出口退税查询 | 旧 HTTP 入口返回 403；找到并改用国家税务总局当前的[出口退税率查询页](https://hd.chinatax.gov.cn/nszx2023/cktslcx2023.html)，未测试实际商品查询。 |
| Telegram 教程 | 依据官方说明重写账户切换、号码管理和恢复条件；旧文中的第三方客户端账户上限未经复核，移除固定数量宣称。 |
| 指纹浏览器、独立 IP、TickTok | 原条目缺少链接和用途。改为具体的账号管理资源，并将 TikTok 官方营销入口归入社交获客分类。 |

### 原始列表中的待复核条目

对应入口保留在 [简体中文目录的待复核资源](readme-zh-hans.md#待复核资源)，按以下依据记录状态：

| 资源 | 本次观察 | 后续核查 |
| --- | --- | --- |
| EC21、Engineering360 | 返回 403。 | 人工确认当前页面及产品用途。 |
| ECPlaza | TLS 握手异常。 | 换网络或浏览器复核，确认是否存在入口迁移。 |
| B2S | 200 响应为空页面，脚本跳转 `/lander`；该页面请求返回 403。 | 核实是否仍提供原 B2B 服务。 |
| TradeManager | 旧入口返回 502。 | 查找官方当前入口并确认产品状态。 |
| WAToolkit | 商店链接迁移后，未取得完整产品详情。 | 通过浏览器或开发者来源确认扩展状态和功能。 |
| Was My Email Read | 请求超时。 | 复核当前页面及邮件追踪服务是否可用。 |

### 新增资源的核查范围

核对了 Firefox Multi-Account Containers、HubSpot CRM、Zoho Invoice、Google Sheets、DHL 和 Maersk 的官方介绍或查询入口；官方信息分类增加海关政务服务入口。核查范围为官方页面和描述，不包含登录后的操作、收费套餐或实际货件查询。TikTok 改用能返回产品介绍的 `ads.tiktok.com` 官方营销入口。

### 更新后的工具检查

使用 markdownlint-cli2 0.23.3 和 lychee 0.24.2 检查全部根目录 Markdown 及 PR 模板。本地文件与标题链接检查通过；GitHub Actions 工作流通过 actionlint 1.7.12 检查。

完整外链扫描与单独 GET 的结果存在差异，以下新增观察需要进一步复核：

| 资源 | 自动扫描观察 | 已有核查依据 |
| --- | --- | --- |
| 海关政务服务、出口退税率查询 | 当前网络无法建立连接。 | 已核对官方资料或页面，README 标注本地访问待复核。 |
| DHL | HTTP/2 协议错误。 | 官方页面可通过资料核查工具打开。 |
| Maersk | 返回 502。 | 已核对官方查询入口和页面标题。 |
| 易之家海关数据 | 连接提前关闭。 | 原始 GET 检查曾返回 200，并显示海关数据查询页面。 |

这些差异保留为网络复核事项；页面用途尚未确认的旧资源继续留在 README 的待复核分类。

### 默认分支启用

提交 `5df5120` 已合入 `master`。[默认分支上的 Actions 运行](https://github.com/tshwangq/awesome-foreign-trade/actions/runs/38348186350)成功，格式、本地文件与标题链接检查通过。外链报告记录 8 项错误和 1 项超时，作为复核线索保留；每周一 02:00 UTC 的检查配置已在默认分支启用。

### 外链复核与处理

本轮结合浏览器页面、公开 DNS 和当前官方资料核查了上述 9 个异常目标。浏览器最初遇到本机代理认证问题，修复访问通路后重新检查；下表采用重新检查的结果。核查范围为公开页面与入口，不包含账号登录、真实货件查询、注册或付费操作。

| 资源 | 复核依据 | 处理结果 |
| --- | --- | --- |
| TradeManager 旧入口 | [公开 DNS 查询](https://dns.google/resolve?name=trademanager.alibaba.com&type=A)返回 NXDOMAIN；官方仍有历史介绍，但旧子域名当前不存在。 | 移除旧入口并保留记录；这不代表已确认整个软件停止服务。另收录独立的 AliSuppliers 移动应用。 |
| Was My Email Read | 域名仍有 A 记录；浏览器 HTTP 请求超时，HTTPS 连接失败，未取得产品内容。 | 保留待复核，尚不能断言服务停止。 |
| EC21 | [当前官方首页](https://www.ec21.com/)可核对产品、供应商和采购需求；浏览器显示 Cloudflare 访问限制。 | 恢复到 B2B 分类，注明部分网络访问受限。 |
| GlobalSpec | [当前官方首页](https://www.globalspec.com/)提供工业产品与供应商目录；浏览器显示网站访问验证。 | 以当前页面使用的 GlobalSpec 名称恢复收录，保留访问限制说明。 |
| ECPlaza | 浏览器连接被关闭，资料核查请求也未取得当前产品页面。 | 保留待复核，尚未确认产品状态或迁移入口。 |
| DHL | [官方追踪说明](https://www.dhl.com/cn-zh/home/tracking.html)仍可通过资料核查工具读取；浏览器遇到 HTTP/2 协议错误，另一次连接为空响应。 | 保留官方资源，明确浏览器访问异常尚待复核。 |
| Maersk | 浏览器可读取追踪表单及提单、集装箱号码说明，虽然页面导航等待曾超时。 | 保留收录并补充号码类型；未测试实际货件查询。 |
| 易之家海关数据 | 浏览器可读取当前海关数据介绍页以及登录、会员入口。 | 保留收录并说明会员服务；未测试实际数据查询或套餐。 |
| TinEye | 官网响应要求 JavaScript；浏览器显示网站安全验证页面。 | 保留资源并注明访问条件，未进行图片检索测试。 |

### 其他历史入口

- B2S 的浏览器最终地址为 `forsale.godaddy.com/forsale/www.b2s.com`，落地页显示访问拒绝。原网址已跳转到域名出售路径，未提供原 B2B 内容，移出待复核表并保留本条历史记录。
- WAToolkit 的商店页跳转到商品错误页，显示“Item not available”及登录提示。本轮未登录商店，保留待复核，不据此宣称扩展已永久下架。

### 新增与补充信息的依据

- AliSuppliers：核对了[官方移动应用入口](https://activity.alibaba.com/page/SupplierAPP_download.html)和 [Google Play 应用详情](https://play.google.com/store/apps/details?id=com.alibaba.icbu.app.seller)中的开发者身份。面向 Alibaba.com 供应商，支持查找询盘和客户消息；未安装应用，未确认会员费用，未宣称它是旧桌面软件的同名后继版本。
- HubSpot CRM：依据[当前官网](https://www.hubspot.com/products/crm)补充网页平台、免费基础功能和付费进阶方案，未写入具体价格或套餐限额。
- Zoho Invoice：依据[官方美国版介绍页](https://www.zoho.com/us/invoice/)补充免费服务与网页、移动端支持；不同地区版本及实际业务适用性需要使用者进一步确认。

后续外链运行结果查看 Actions 中的 `external-link-report`；改变收录状态时，在本文件新增对应日期的记录。

### 第一次迭代：业务路径与官方查询

启动时工作区干净，GitHub 无未关闭的 issue 或 Pull Request。[最近默认分支检查](https://github.com/tshwangq/awesome-foreign-trade/actions/runs/38352892954)通过；外链报告的 10 项错误和 1 项超时合并后对应 8 个不同的目标，重复出现于目录和历史记录。本轮优先补齐市场研究、英国企业登记核验与欧盟进口要求查询，并提供资源使用路径。

| 新增资源 | 官方依据与收录范围 | 验证范围 |
| --- | --- | --- |
| UN Comtrade | [贸易数据参数说明](https://uncomtrade.org/docs/content-of-data/)支持按商品、报告方、伙伴和期间查询；[数据范围说明](https://uncomtrade.org/docs/does-un-comtrade-provide-buyer-supplier-level-data/)明确不提供买卖企业名称和联系方式。 | 核对官方文档与公开入口；主页依赖脚本，未执行数据查询或下载。 |
| Companies House | [英国官方服务说明](https://www.gov.uk/get-information-about-a-company)及登记搜索页支持公司资料、登记地址和申报文件核对。 | 核对公开搜索页和文档；未查询特定客户，未登录或订阅提醒。 |
| Access2Markets | [欧盟进口信息说明](https://policy.trade.ec.europa.eu/help-exporters-and-importers/importing-eu_en)列出关税、原产地规则、进口手续和产品要求；使用官方 My Trade Assistant 入口。 | 核对官方介绍与入口；未执行具体商品的税率、归类或要求查询。 |

新增 `getting-started.md`、`ROADMAP.md`，并在贡献指南中明确每轮复核输入、重复异常处理和验收流程；`AGENTS.md` 增加相应文档索引。

本机 HTTP GET 中，UN Comtrade、Access2Markets 和联合国、欧盟依据页均返回 200；Companies House 搜索页与英国官方说明遇到代理连接异常，但资料核查工具可读取对应正文，保留访问差异。ECPlaza 的本机请求仍有 TLS 异常。响应状态与页面用途分别核查，不以单次网络错误决定收录状态。

ECPlaza 本次公开页面请求仍未取得内容，限定域名检索也没有结果，继续待复核；WAToolkit 与 Was My Email Read 本轮未取得新证据，保留原核查状态与日期。3 个待复核条目留作下一轮候选。

本轮使用 markdownlint-cli2 0.23.3 检查 8 个 Markdown 文件，无格式问题；lychee 0.24.2 的本地文件与标题链接检查通过。已渲染并查看修改后的文档，确认业务路径表、计划表和导航链接结构。

本机完整外链扫描记录 15 项错误、1 项超时，合并后为 11 个不同的异常目标。它包含英国官方页面的代理访问差异，以及海关、退税入口的本地连接问题；不能与此前 GitHub runner 的 8 个异常直接视为同环境趋势。公开资料已确认的入口保留收录，异常供后续复核，不放宽检查规则。对应提交的 GitHub 自动检查结果以 Actions 运行记录和附件为准。

## 2026-12-21

新增 [StoreAtlas HS 编码查询](https://storeatlas.cc/tools/hs-code-lookup)。页面返回 HTTP 200，说明可按编码前缀或英文关键词查询 HS 4 位品目与 6 位子目。数据按 HS 2022 结构整理，采用美国 USITC HTS 税则表措辞，非 WCO 官方文本。

本次仅核对公开页面及数据来源说明，未实际执行商品查询或验证归类结果。未独立核实收费和注册要求，目录不作说明。

### 外贸独立站 GEO 获客

在[资源目录](readme-zh-hans.md#geo-生成式引擎优化)和[使用指南](getting-started.md#业务路径)中加入[外贸独立站 GEO 指南](geo.md)。新增的 7 个官方网址均通过 HTTPS GET 返回 200，逐项核查了页面用途。

- Google Search Console 介绍页、网址检查帮助和生成式 AI 搜索指南用于核对索引、展示条件及效果报告。
- OpenAI 和 Perplexity 爬虫文档用于区分搜索抓取、模型训练和用户触发的访问。
- Bing Webmaster Tools 公开入口依赖 JavaScript，已在 Linux 上用 Chrome 143.0.7499.192 查看渲染后的介绍页，并根据微软官方文章确认 AI Performance 的引用统计范围。

平台依据见[分平台检查](geo.md#分平台检查)。未登录后台或操作真实独立站。帆布袋采购问题、英文产品页与复查记录均为虚构示例，未验证搜索曝光或询盘效果。

markdownlint-cli2 0.23.3 和 lychee 0.24.2 本地文件及标题链接检查通过，已预览目录、步骤、表格及文档间的链接。本机全站外链扫描有 12 项错误，去重后涉及 10 个既有网址。与本次改动前的主分支 Actions 运行 `50710808267` 相比，本机还观察到 TradeKey 返回 403，保留原收录状态，待后续复核。新增的 7 个网址均未列入异常报告。

### 资源目录多语言版本

以[简体中文目录](readme-zh-hans.md) 的 `58acffb` 版本为基准，新增[繁体中文](readme-zh-hant.md)和[英文](README.md)目录。核对了 11 个分类、链接顺序、核查日期及 3 个待复核条目的状态。译文沿用原有来源和验证范围，配套教程仍为简体中文。本次未重新验证各平台的业务功能。

### 多语言目录与英文首页

按 #14 分批调整目录。以 `38464b1` 为基准，保留独立的[简体中文目录](readme-zh-hans.md)，将中文指南、迭代计划与维护记录中的分类链接指向该版本。新增[日语目录](readme-ja.md)，核对各分类的链接顺序、核查日期和待复核表格。译文沿用原有核查范围，未重新测试各平台的业务功能。

默认首页切换为[英文目录](README.md)，简体中文、繁体中文和日语目录均可直接切换到英文首页。已核对首页与原英文版的条目及目录跳转。

新增[西班牙语](readme-es.md)和[葡萄牙语](readme-pt.md)目录。逐分类对照链接，核对官方与第三方来源、适用范围、核查日期和待复核原因。两版均标明配套文档使用简体中文。

六版均有 11 个分类、39 个已收录条目和 3 个待复核条目。逐版检查了页首的语言切换、分类锚点及表格渲染。[原英文入口](readme-en.md)保留原有章节标题，可跳转到英文首页对应位置。外链目标集合未变，重复出现的链接按网址去重后复核。

后续资源变更以英文首页为准，同步简体中文、繁体中文、日语、西班牙语和葡萄牙语的条目、分类、链接与状态。分批提交时，在同一议题跟踪至六版核对完成。

## 2026-12-22

### 外链报告复核与待复核条目清理

对比最近两份 GitHub Actions 外链报告：[定时检查 50762073187](https://github.com/tshwangq/awesome-foreign-trade/actions/runs/50762073187)（总计 550 条、错误 59 项、超时 7 项）与[最新推送检查 50764150836](https://github.com/tshwangq/awesome-foreign-trade/actions/runs/50764150836)（总计 512 条、错误 51 项、超时 6 项）。异常总数减少系 `readme-en.md` 改为英文首页跳转页所致；按最终 URL 去重后，两份报告的异常目标完全一致，共 8 项错误、1 项超时（9 个不同目标）。2026-12-21 本机观察到的 TradeKey 403 未出现在这两次 Actions 报告中。

| 资源 | 自动报告与公开检索核查 | 分类与处理 |
| --- | --- | --- |
| ECVV（`www.ecvv.com`） | **新增异常**：两份报告均提示 SSL 证书过期。公开检索未见官方停运公告，可见其关联区域站点与业务介绍。 | 不以证书错误推断停运，暂保留在 B2B 平台分类，列入下一轮实测复核证书与页面内容。 |
| WAToolkit（`fedimamkpgiemhacbdhkkaihgofncola`） | **待复核安全结论**：[GitLab 威胁情报技术说明](https://gitlab-com.gitlab.io/gl-security/security-tech-notes/threat-intelligence-tech-notes/malicious-browser-extensions-feb-2025/)（2025-02-13）将其列为所有权变更后被植入恶意代码的 Chrome 扩展之一（涉及剥离 CSP 头与注入混淆脚本进行广告和 SEO 欺诈，已于 2025 年初从商店下架）；原作者亦在 [GitHub 仓库](https://github.com/cprcrack/WAToolkit)声明不再拥有商店版扩展。 | 确认存在安全风险，移出待复核资源表，不在目录保留其商店链接；提示读者勿安装该扩展 ID。 |
| ECPlaza（`ecplaza.net`） | 已知待复核；两份报告均为连接被拒绝（此前曾观察到 TLS 握手异常与连接关闭）。公开检索未见官方停运公告。 | 保留在待复核表，待人工换网或浏览器复核当前页面。 |
| Was My Email Read（`wasmyemailread.com`） | 已知待复核；两份报告均请求超时。公开检索虽有第三方摘要称其停止服务，但未查到官方关闭公告。 | 不以超时或第三方摘要推断停运，继续保留待复核。 |
| DHL、EC21、GlobalSpec、TinEye、Maersk、易之家海关数据 | 均为 2026-10-13 已记录的已知访问限制或网络异常（HTTP/2 错误、403、502、连接重置），本轮无新的停运或迁移依据。 | 维持现有收录状态与说明，不刷新原有核查日期。 |

多语言同步进度：受单次变更文件数限制，本批先以[英文首页](README.md#resources-pending-review)为准，同步移除[简体中文](readme-zh-hans.md#待复核资源)、[繁体中文](readme-zh-hant.md#待複核資源)和[日语](readme-ja.md#再確認中のサービス)目录中的 WAToolkit 待复核条目（4 版待复核表均更新为 2 条）；[西班牙语](readme-es.md#recursos-pendientes-de-revisión)与[葡萄牙语](readme-pt.md#recursos-pendentes-de-revisão)目录的同项移除将在同一议题中由下一批补齐。

本次核查范围为 GitHub Actions 外链报告比对与公开网页检索，未在本机执行实时 TLS 握手测试、浏览器访问复核、扩展安装或账号登录操作；Markdown 格式与站内链接检查由后续工作流验证。

## 2027-01-02

### 第一轮运营审计与多语言同步

- 西班牙语与葡萄牙语目录移除 WAToolkit 待复核条目，六版目录待复核表统一为 2 条；依据为 2026-12-22 已记录的安全结论，目录不再保留该扩展商店链接。
- 审计 9 个开放 Pull Request。#23 Seonix AI Crawler Checker、#26 TradeInt 官方贸易统计入口对照、#27 FactoryToDock Landed Cost Calculator 已披露利益关系，公开页面内容、分类与条目描述一致，未发现重复收录；维护方同步简体中文、繁体中文、日语、西班牙语和葡萄牙语条目。
- 本轮核查范围为公开页面、投稿披露、目录重复与分类，不包含登录、付费、真实询盘、真实货件或业务操作测试。TradeInt 页面含付费数据服务的获客入口；Seonix 工具页同时承担其 SaaS 获客，页面关于服务器不保留副本的说法未实测；FactoryToDock 明确声明计算结果不是海关建议，税率仍需向报关行确认。
- #28、#24、#25、#17 需要投稿者修改后复核；#22 的官方定价与数据源存续状态待复核；#9 与外贸业务流程关联不足，不收录。
