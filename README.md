# yycf1

**AI applications · Agents · Developer tools**

围绕文献研究、代码修复和开发流程，构建可以运行、验证和回看的 AI 应用。
目前主要使用 Python，关注检索证据、工具执行，以及测试反馈如何帮助 Agent 完成任务。

[Projects](#selected-projects) · [Engineering notes](#engineering-notes)

## Selected projects

### [Paper Research Agent](https://github.com/yycf1/paper-research-agent)

**个人科研文献阅读助手** — 从论文检索、导入和精读，到带来源的问答与跨论文比较。

结合向量检索、BM25 和重排组织证据；保留原文引用与内容版本，通过 Web、CLI 和 MCP 使用共用工具。

`Python` `FastAPI` `LangGraph` `Chroma` `React / TypeScript`

[架构](https://github.com/yycf1/paper-research-agent/blob/main/docs/architecture.md) · [使用说明](https://github.com/yycf1/paper-research-agent/blob/main/docs/usage.md) · [验证记录](https://github.com/yycf1/paper-research-agent/blob/main/docs/validation.md)

### [Session Trash](https://github.com/yycf1/dsh-plugin-delete-session)

**开发工具小项目** — 为 DeepSeek Harness 提供会话删除、撤销和本地回收站，关注失败回滚与文件操作安全。社区插件。

`JavaScript` `Plugin development`

## Engineering notes

- [工具权限与任务意图](https://github.com/yycf1/paper-research-agent/blob/main/docs/intent-and-permissions.md)：将模型决策与宿主执行约束分开。

实现细节与复现命令记录在各项目仓库中。
