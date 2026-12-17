# surge-modules

## Google Gemini 分流

在使用 `Surge_SmartGroup.conf` 的 iOS Surge 中启用 `gemini.sgmodule`，即可将 Gemini 网页、App 和 API 流量分流到现有的 `AllServer` 策略组。在规则模式下打开「代理 → AllServer」手动选择订阅节点。

如需在「代理」列表中显示独立的 `Gemini` 策略组，请使用包含该组及其分流规则的 `Surge_SmartGroup_Gemini.conf`，并关闭此模块。Surge 模块只能引用主配置中已有的策略组。 [Surge 模块文档](https://manual.nssurge.com/profile/module.html)
