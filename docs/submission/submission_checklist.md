# SocialPilot AI 初赛提交检查清单

## 1. 核心文档

- [x] README存在并已按冻结版本同步
- [x] Architecture文档已覆盖Qwen、Wanx、Execution Pipeline和Artifact
- [x] Current Status为Competition Demo Ready
- [x] Performance-to-Prompt未实现边界已明确
- [x] S2提交材料已进入冻结checkpoint

## 2. Demo Video

- [x] 已保存真实Wanx MP4：`demo_assets/verified_wanx_output.mp4`
- [x] 已验证H.264、3秒、720×1280、9:16、30fps
- [x] 已记录SHA-256并完成人工播放确认
- [x] Demo MP4已选择性提交到GitHub仓库
- [x] 已完成2分18秒产品演示视频：1920×1080、30fps、H.264、完整字幕
- [x] 产品演示视频保存在私有比赛附件中，不依赖临时供应商URL
- [ ] 正式提交前由负责人再次完整播放最终演示视频

## 3. Screenshots

- [x] Overview截图：`01-overview.png`
- [x] Copy Matrix截图：`02-copy-matrix.png`
- [x] AI Video Blueprint截图：`03-video-blueprint.png`
- [x] Wanx真实生成证据图：`04-wanx-generation-evidence.png`
- [x] Growth Copilot截图：`05-growth-copilot.png`
- [x] Presentation Mode流程截图：`06-presentation-flow.png`

正式截图保存在私有比赛附件中；旧黑屏播放器截图未进入最终清单或ZIP。

## 4. Demo Walkthrough / PPT / PDF / ZIP

- [x] 1—3分钟比赛演示视频（私有附件）
- [x] 10页可编辑技术方案PPTX（私有源文件）
- [x] 10页16:9技术方案PDF（私有附件）
- [x] Markdown架构说明：`docs/architecture.md`
- [x] 架构图PNG与SVG（私有附件）
- [x] 最终提交附件ZIP（14个文件，已解压验证，小于200MB）

PDF、视频、正式截图、架构图导出和ZIP属于私有比赛附件，不提交到GitHub。

## 5. GitHub

- [x] GitHub仓库已创建并保持Public：`https://github.com/xxx227ny/SocialPilot-AI`
- [x] `main`分支已推送
- [x] 当前公开远端commit：`9c388b38370aa8990a69a239a725d50c4154946b`
- [x] README、backend、frontend、docs、demo_assets已验证可访问
- [x] Demo MP4已选择性提交
- [x] Raw API诊断脚本已排除
- [x] `.env`、SQLite数据库、备份和`dist`已排除
- [x] Git Author与Committer邮箱已替换为GitHub noreply
- [x] 完整安全扫描已通过
- [x] 全程使用白名单暂存，未使用`git add .`

## 6. API Evidence

- [x] Qwen真实验证报告：`docs/qwen_verification.md`
- [x] Qwen真实smoke代码
- [x] Wanx真实smoke代码
- [x] Wanx成功视频资产已提交并可从GitHub读取
- [x] Wanx脱敏验证摘要已完成并放入私有ZIP
- [x] Wanx异步任务链、Artifact与稳定本地资产已在技术方案中说明

## 7. Final Quality Gate

- [x] Backend默认pytest：86 collected，84 passed，2 skipped，0 failed，1 warning
- [x] 真实Qwen/Wanx smoke默认skip，未调用真实AI
- [x] Ruff：All checks passed
- [x] Frontend独立TypeScript检查通过
- [x] Frontend production build通过：Vite转换118个模块
- [x] 技术方案PPTX布局溢出检查通过
- [x] 技术方案PDF 10页逐页渲染视觉QA通过
- [x] 最终演示视频元数据与11个关键时间点画面检查通过
- [x] 最终ZIP解压、哈希一致性和敏感信息扫描通过
- [x] 原项目仍保持`master@98772160208840eff2f00b97b78ae34809b1786f`
- [x] `competition-freeze-v1`仍指向冻结commit

## 8. Limitations

- [x] Performance-to-Prompt未实现
- [x] 自动第二版Copy/VideoProject未实现
- [x] 创意版本追踪未实现
- [x] 长期视频对象存储未实现
- [x] 当前Artifact URL可能过期，比赛播放使用已保存本地资产
- [x] Live Wanx Demo默认关闭且当前成功Artifact会触发复用
- [x] 不支持自动投放或自动预算调整
- [x] Demo Snapshot不代表实时AI结果或真实广告归因

## 9. 正式提交前剩余人工事项

1. 在受控比赛表单中填写团队姓名、电话和邮箱。
2. 核对平台最新附件大小、格式和字数限制。
3. 再次完整播放最终演示视频并打开PDF、ZIP。
4. 第8项上传私有最终ZIP；第9项填写公开GitHub链接。
5. 由负责人执行正式提交。

## 10. 当前状态

技术材料已达到“可随时提交”状态。GitHub公开仓库保持既有内容；本清单仅记录私有比赛附件已完成，不将PDF、视频、截图或ZIP提交到GitHub。
