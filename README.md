# AI 味检测器 · ai-tell

> 测出你的稿子哪几句像 AI 写的，给出可解释的分数与证据，再按七个动作改成人话。

![AI 味检测器](./market/social-preview.png)

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-111827)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e)](./LICENSE)
[![No deps](https://img.shields.io/badge/依赖-无-0ea5e9)](#)

---

## 一句话

```
$ python scripts/ai_tell.py 我的稿子.md

AI 味：85.1 / 100    一眼 AI：结构、用词、节奏三样都在报警
字数：284 个汉字   模式：article

  套话黑话   100.0  ████████████████████  权重 24%
  空转收尾   100.0  ████████████████████  权重 22%
  对称句式   100.0  ████████████████████  权重 16%
  抽象大词   100.0  ████████████████████  权重 14%
  具体性缺失  100.0  ████████████████████  权重 14%
  结构模板    50.0  ██████████··········  权重 14%
  句长均匀     0.0  ····················  权重 10%
```

改完同一篇内容，**85.1 → 0.0**，字数还少了 20 个。完整对照见 [`examples/01-before-after.md`](./examples/01-before-after.md)。

---

## 为什么这个东西不会又是「提示词汇编」

| | 常见的「去 AI 味」prompt | 这个 skill |
| --- | --- | --- |
| 输出 | 一段改写后的文字 | 分数 + 七个维度 + 逐句证据 + 改写 |
| 判断 | 靠模型自己说「更像人了」 | 确定性脚本，同一输入永远同一分数 |
| 可比较 | 不能 | 改前改后可以量化，能进 CI |
| 可解释 | 不能 | 每个扣分点都指向具体词、具体句 |
| 误判 | 无法自查 | 引号里的引用不扣分；`--mode doc` 排除技术文档的正当结构 |

**它是个量具，不是一个 prompt。**

## 安装

```bash
git clone https://github.com/zhbehx/ai-tell.git ~/.claude/skills/ai-tell
```

## 用法

```bash
# 基础检测
python scripts/ai_tell.py draft.md

# 看证据：到底是哪几句露了馅
python scripts/ai_tell.py draft.md --explain

# 卡住不让发：超过 60 分退出码 1
python scripts/ai_tell.py draft.md --fail-over 60

# 技术文档模式（小标题/列表不计入扣分）
python scripts/ai_tell.py README.md --mode doc

# 管道输入
pbpaste | python scripts/ai_tell.py -

# 结构化输出
python scripts/ai_tell.py draft.md --json

# 英文稿（默认 --lang auto 会自动判断，也可显式指定）
python scripts/ai_tell.py draft.md --lang en
```

退出码：`0` 正常 / `1` 触发 `--fail-over` / `2` 文件错误或文本过短。

## 离线查看与对比

```bash
python scripts/ai_tell.py examples/fixtures/ai_draft.txt --json > before.json
python scripts/ai_tell.py examples/fixtures/human_draft.txt --json > after.json
```

双击打开仓库里的 [tools/report.html](tools/report.html)，先拖入 `before.json`，再拖入 `after.json`。手机上点「导入 JSON」选文件。页面只在本机读取结果，无需安装依赖或联网。

导入多份时，默认用第一份和最后一份对比。用下拉框切换稿件，或点「⇄」交换。箭头表示当前稿相对对比稿的分数变化，证据来自当前稿。缺失维度标为「无数据」，不按零分算。

## 七个维度

| 维度 | 权重 | 抓什么 |
| --- | --- | --- |
| 套话黑话 | 24% | `赋能`、`闭环`、`抓手`、`颗粒度`、`底层逻辑`、`降本增效` |
| 空转收尾 | 22% | 「希望对你有所帮助」「让我们一起」「综上所述」 |
| 对称句式 | 16% | 不是…而是…／不仅…而且…／一方面…另一方面… |
| 结构模板 | 14% | 前言/背景/总结、等长分段、列表占比过高 |
| 抽象大词 | 14% | `至关重要`、`深远影响`、`极大提升`、`充分发挥` |
| 句长均匀 | 10% | 句长变异系数 < 0.40（机器节拍器） |
| 具体性缺失 | 14% | 每千字数字/日期/引号原话不足 |

**分档**：≥75 一眼 AI ｜ 60–74 很像 AI ｜ 40–59 有点味 ｜ 20–39 基本像人 ｜ <20 很有人味

## 七个改写动作

按性价比排序，详见 [`references/rewrite-playbook.md`](./references/rewrite-playbook.md)（含 30 组对照）：

**删**（删空转句）→ **换**（黑话换成动作）→ **减**（对称句留一半）→ **破**（打掉句长节拍器）→ **添**（每 150 字加一个具体物）→ **挪**（先场景后结论）→ **留**（承认一次判断错误）

最难伪造的是最后一个。AI 会写「我也曾遇到挑战」，人会写「我第一版做错了，赔了 4 万」。

## 校准数据（都是脚本实跑）

中文：

| 样本 | 分数 | 说明 |
| --- | --- | --- |
| 典型 AI 稿（三段式 + 黑话 + 空转收尾） | **85.1** | 一眼 AI |
| 典型 AI 稿（更极端） | **91.1** | 六维全满 |
| 真实公众号风格（有细节、有代价） | **8.2** | 很有人味 |
| 技术文档 | **10.0** | doc 模式 |

英文（v1.0.1 新增）：

| 样本 | 分数 | 说明 |
| --- | --- | --- |
| AI 稿（delve / leverage / hope this helps） | **82.0** | 一眼 AI |
| 人写稿（有具体失败与代价） | **12.3** | 很有人味 |

语言由 `--lang auto` 自动判断（按中文汉字与英文词的比例），也可用 `--lang zh/en` 显式指定。

## 仓库结构

```
ai-tell/
├── SKILL.md                      # 三条前提 + 六维 + Step 1–5 + 交付格式 + 反模式
├── references/
│   ├── ai-patterns.md            # 每个维度抓什么、AI vs 人对照表、分档
│   └── rewrite-playbook.md       # 七个动作 + 30 组前后对照
├── scripts/
│   └── ai_tell.py                # 零依赖检测器（引号遮蔽 / 双模式 / CI 阈值）
├── tools/
│   └── report.html               # 离线查看 JSON 报告和对比稿件
├── examples/
│   └── 01-before-after.md        # 85.1 → 0.0 完整对照 + 逐条改动说明
└── .github/workflows/ci.yml      # frontmatter + 编译 + 冒烟 + 死链检查
```

## 能进 CI

```yaml
- name: 稿子不许像 AI 写的
  run: python scripts/ai_tell.py drafts/*.md --fail-over 60
```

这也意味着：**它给出的不是一个模糊感受，而是一个能卡住流水线的数字。**

## 我们把自己也测了一遍

这个 README 第一次跑出来是 **48.6 分**（doc 模式）。原因很具体：文里列举了「赋能」「闭环」「抓手」这些要被检测的词，脚本把它们当成了「你在用这些词」。

于是做了两件事，都是产品级修复而不是调分数：

1. **加引号遮蔽**：引号、书名号、行内代码里的内容不参与统计（引用 ≠ 使用）。
2. **文档里列举术语时用反引号标出来**，读者也知道那是术语而不是我的口头禅。
3. **围栏代码块整体遮蔽**：README 里贴的终端输出、命令示例，不该被当成我的行文风格。

现在本仓自测：

```
$ python scripts/ai_tell.py README.md --mode doc
AI 味：2.9 / 100    很有人味：细节密度和节奏都自然
```

**校准没有被这次修改影响**：AI 稿仍是 85.1，人写稿仍是 0.0。CI 里有断言守着这两个数（`ai >= 75`、`human <= 20`、差值 `>= 50`）。

## 相关 skill

写作与工具：[爆款文案工坊](https://github.com/zhbehx/viral-copy)（出稿 · 结构、钩子、标题）

职场五件套：[简历对岗改写](https://github.com/zhbehx/resume-tailor) · [面试陪练](https://github.com/zhbehx/interview-coach) · [汇报写作](https://github.com/zhbehx/weekly-report) · [PPT 叙事大纲](https://github.com/zhbehx/slide-story) · [会议纪要](https://github.com/zhbehx/meeting-actions)

- **避坑与决策**：[JD 红旗检测](https://github.com/zhbehx/jd-redflag) · [合同风险扫描](https://github.com/zhbehx/contract-redflag) · [会议成本](https://github.com/zhbehx/meeting-cost)
- **发布与沟通**：[隐私自查](https://github.com/zhbehx/privacy-scan) · [职场语气](https://github.com/zhbehx/tone-check)

共同点：零依赖、中文优先、每个都带一个确定性检查脚本。

## 和写作类 skill 怎么配合

- 先用 [`viral-copy`](https://github.com/zhbehx/viral-copy) 出稿（结构、钩子、标题）。
- 再用本仓测一遍（语言是不是像人写的）。
- 前者管「有没有人愿意看」，后者管「看完觉不觉得你在糊弄」。

## 三个诚实的局限

1. **它测语言特征，不测内容价值。** 0 分也可能是一篇废话。
2. **它不认生僻写法。** 有意打破节奏的实验文本可能被误判——看证据，别只看分数。
3. **英文词库仍是第一批。** v1.0.1 已支持英文（对应 issue #1），但英文黑话清单只有 30 条，覆盖面远不如中文的 60+ 条。欢迎 PR 扩充 `EN_JARGON`。

> `market/social-preview.png` 是本仓的社交预览图（1280×640），用于 README 顶部与分享卡片。改文案后跑 `python market/make_preview.py` 重新生成（需要 Pillow）。

## 自定义

1. **加你们行业的黑话**：`scripts/ai_tell.py` 顶部 `JARGON` 列表，加一个词就生效。
2. **调权重**：`WEIGHTS` 里改，`article` 与 `doc` 两套独立。
3. **加维度**：照着 `score_jargon` 写一个返回 `(0–100, 证据列表)` 的函数，加进 `analyze`。

## FAQ

**Q：0 分是不是就完美了？**
A：不是。0 分只代表「没有明显的模板痕迹」。文章好不好，还得看有没有值得转发的信息。

**Q：为什么引号里、代码块里的词不算？**
A：引用一个词和真的用这个词是两件事。脚本统计前会先遮蔽三类内容：引号与书名号、行内代码、围栏代码块（``` 包起来的部分）。写文档时难免要举例说明某个词，那不叫你的文风。

**Q：技术文档分数高怎么办？**
A：加 `--mode doc`。小标题和列表是文档的必需品，不该被当成 AI 味。

## License

[MIT](./LICENSE)

---

本仓库是 [zhbehx 的 Agent Skill 合集](https://github.com/zhbehx) 之一。

觉得有用就点个 ⭐，是我继续加词库、加行业的动力。

<!-- zhbehx-collection-footer -->
