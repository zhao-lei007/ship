# ship

一个用于**自动发版／提 PR（ship workflow，交付流程）**的 Skill。

## 这个 Skill 是干什么的
它把一条典型交付链串起来：
- merge base branch（先合并基线分支）
- run tests（跑测试）
- 做 pre-landing review
- bump VERSION（版本号处理）
- update CHANGELOG
- commit / push
- create PR

它的目标不是“问很多次确认”，而是把该自动化的交付动作尽量自动跑通。

## 什么时候用
适合这些场景：
- 你已经在 feature branch 上完成开发
- 想把测试、版本、CHANGELOG、PR 创建一把走完
- 希望 ship 前自动补足文档和 review 信息

## 核心输出
通常会产出：
- 通过测试的已整理分支
- 版本号与 CHANGELOG 更新
- PR body 中的摘要、测试、review、TODO 信息
- 最终 PR URL

## 不适合的场景
它不适合：
- 还没进入可交付状态
- 存在大量未决架构问题
- 用户还没明确是否要创建外部 PR

## 相关 Skills
- `review`：合并前审查
- `document-release`：文档同步
- `qa`：实现后的流程验证

