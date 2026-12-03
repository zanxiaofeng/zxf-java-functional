# Java 函数式编程系列索引

本系列用三个视角组织同一主领域：**机制（怎么用）→ 生态（用什么）→ 理论（是什么、缺什么）**。

## 推荐阅读顺序

| 顺序 | 文章 | 主要内容 | 版本与状态提示 |
|---|---|---|---|
| 1 | [Java 函数式编程深度解析](java-functional-programming-guide.md) | Lambda、Stream、Optional、FP 与 OOP 融合、ADT、Result、性能与近期 JDK 特性 | 仓库工程基线 Java 21；Gatherers 需 Java 24，9.3 节含 Java 25 / preview 示例 |
| 2 | [Java 函数式生态与领域建模参考](java-functional-ecosystem-guide.md) | Vavr、jOOλ、Pragmatica、fmodel、Dewdrop、jOOQ 与完整参考项目 | 版本与维护状态初核于 2026-11，2026-12-03 复核关键来源；是精选而非生态穷举 |
| 3 | [函数式类型类知识体系](java-functional-typeclass-guide.md) | Semigroup/Monoid、Functor/Applicative/Monad、Traversable、 optics、Transformer 与 Java 对照 | 第 1—4、9—10 节为核心路径；第 5—8 节为可选进阶；库状态见第 11 节 |

## 跨篇衔接

- 主篇解释 `map` / `flatMap` / `reduce` 的 Java 行为与工程契约；理论篇进一步区分 **API 同形** 与 **满足类型类定律**。
- 主篇手写 `Result`、ADT 与 Decider；姊妹篇评估可复用库和完整实现，理论篇解释其组合结构。
- 主篇 4.6 节集中讨论 reduce、顺序折叠与并行边界；6.6、7.2、9.1 节回链，不重复展开。
- 第三方库的版本、成熟度和源码静态阅读结论以各篇"时效性说明与状态快照"为准，引入前仍应复核。
