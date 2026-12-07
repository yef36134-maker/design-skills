# Design Skills

一套面向设计交付的 skill 集合：**一个负责「评」，一个负责「做」**。

不是提示词合辑，而是两个能落地的工作流——各自有输入、产物和验收标准，可以单独用，也可以串起来用。

---

## 两个 skill

| skill | 解决什么 | 什么时候触发 | 产物 |
|---|---|---|---|
| [design-review-rubric](design-review-rubric/) | 方案好不好，别靠感觉 | 「评审这个方案」「帮我对比两个方向」「这个稿子行不行」 | 五问场景卡 + 0–4 分维度评分 + 闸门结论 |
| [ui-reproduce](ui-reproduce/) | 稿子做得准不准，要能量 | 「按这个稿子还原」「还原度不够」「检查并改到 90 分」 | spec + 页面 + score.json（还原度分） |

---

## 怎么配合

```
设计阶段            交付阶段
─────────          ────────────────────────
评方案              拆解 → 还原 → 评分 → 回炉
design-review      ui-reproduce
-rubric
```

- 还在几个方向之间选 → 用 **design-review-rubric**，先把"对不对"定下来
- 方向定了，开始出页面 → 用 **ui-reproduce**，把"像不像"量出来

两个 skill 的边界很清楚：**一个管判断，一个管还原**。互不依赖，可以分开装。

---

## 安装

```bash
# 项目级
cp -r design-skills/design-review-rubric <your-project>/.agents/skills/
cp -r design-skills/ui-reproduce       <your-project>/.agents/skills/

# 用户级（DSH）
cp -r design-skills/design-review-rubric ~/.dsh/skills/
cp -r design-skills/ui-reproduce       ~/.dsh/skills/
```

`ui-reproduce` 零依赖，只要求本机有 Chrome / Edge / Chromium 和 Node.js 22+。

---

## 目录

```
design-skills/
├── README.md
├── design-review-rubric/
│   ├── SKILL.md        五问场景卡 + 两层评分 + 闸门
│   └── README.md
└── ui-reproduce/
    ├── SKILL.md        禁则 → 拆解 → 模块化还原 → 评分回炉
    ├── references/     forbidden / spec-schema / rules / scoring
    ├── scripts/        verify.mjs（量测 + 打分）
    └── examples/       一份合格、一份故意做错
```

---

## 设计原则

1. **判断和交付分开**：评审不该被还原细节淹没，还原不该被审美争论拖住。
2. **能判定的才写进去**：每一条规则都要能被脚本或评分卡抓到，不写"要高级"这种话。
3. **缺失就停**：数据不全时提问，不替设计师做决定。

---

## License

MIT © 冯青松

> `ui-reproduce/scripts/lib/cdp.mjs` 是本地浏览器驱动辅助，发布前请确认来源与许可证。
