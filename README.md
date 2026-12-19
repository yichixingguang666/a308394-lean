# 二元二次型的下降法与指数丢番图方程 2ᵃ − 2 = qᵇ − q

*Descent on Binary Quadratic Forms and the Exponential Diophantine Equation 2ᵃ − 2 = qᵇ − q*

**赵庆涵** 主导数学科研与成果整合。吴峻瑶、刘禄成、于谦参与团队讨论与协作。

若 q 为奇素数、a 和 b 为正整数，等式两侧的公共值 N 为正，则 **N = 6**。反过来，2³ − 2 = 3² − 3 = 6。正值条件不可省略，因为一次幂会给出 0。2184 = 3⁷ − 3 = 13³ − 13 涉及两个奇素数底，超出本次证明范围。

[下载完整 ZIP](https://raw.githubusercontent.com/yichixingguang666/a308394-lean/main/downloads/A308394-Lean.zip) · [一页案例卡](gallery/case-card.pdf) · [四页项目介绍](project.pdf) · [完整数学说明](gallery/4_详细说明.md) · [Lean 主证明](proofs/oeis-a308394.R1.H1.lean) · [分支测试](branch_test.lean) · [本机复验输出](evidence/lean-output.txt)

### 1 分 51 秒交互演示

[播放或下载 MP4](https://raw.githubusercontent.com/yichixingguang666/a308394-lean/main/media/Proof-demo.mp4) · [浏览器演示源码](web/proof.html)

下载 ZIP 并解压，双击 `web/proof.html`。录屏通过 Playwright 在本机浏览器连续操作，未剪辑、无解说。枚举和下降算例由网页即时计算，最后一节读取的是本机先前复验生成的原始日志。视频没有现场重编 Lean，也不代表 AStudio 的会话记录。

| 约略位置 | 可操作内容 |
| --- | --- |
| 00:00 | 切换底数条件和指数上限，对照 6 与 2184 |
| 00:30 | 将正公共值写作 2qh，分开 h = 1 与 h > 1 |
| 00:55 | 用 q = 11 的两组坐标检验二次型下降 |
| 01:30 | 选择包内 `evidence/lean-output.txt`，逐条比对两条目标的公理 |

![从原方程到二次型下降](media/Descent.png)

## 核验这项成果

1. 解压后双击 [web/index.html](web/index.html)，在指数上限 10 和 4 之间切换，观察搜索结果。此处仅作有限枚举。
2. 查看 [上游归约](reductions/oeis-a308394.R1.lean) 的 H1 与 H2。主证明 OMA.solution 解决 H1。本地测试 audited_base_two 将 H1 接回归约，得到完整的底数 2 分支。
3. [上游 PR #322003](https://github.com/lefttosolve2/open-math-agents/pull/322003) 的 [GitHub Actions](https://github.com/lefttosolve2/open-math-agents/actions/runs/50484255493/job/155772764775) 已通过对 H1 的内核检查。检查日志中的 accepted 仅对应这项验算。本文不主张解决 H2 或整个 A308394 猜想。

[提交原图](media/PR-322003.jpg) · [完整验算页](media/Actions-322003.jpg) · [机器判定原图](media/Verdict-322003.jpg)

![GitHub Actions 原始返回，Record PR number 第 9 行](media/Verdict-322003.jpg)

## 复现与证据说明

上游题面 statements/oeis-a308394.lean 中保留未解决的总命题 main，编译会提示 sorry。检查目标各自的公理依赖更重要。实测 OMA.solution 与 audited_base_two 均仅列出 propext、Classical.choice、Quot.sound，无 sorryAx。evidence 中 job.json 和 files.json 为 GitHub 字段摘录，lean-output.txt 为本机重新编译的原始输出。gallery 仅含可展示资料。SHA256SUMS.txt 用于核对分发文件。

## 验证
Python 3.10+、elan、Git。首次需联网下载 Lean 4.33.1 及 Mathlib。仓库根目录依次执行

```
python scripts/test_descent.py
lake update
lake exe cache get
lake env python verify.py
```

检查 OMA.solution 与 audited_base_two 的公理输出，允许 propext、Classical.choice、Quot.sound。verify.py 在临时目录编译上游声明及归约，再追加本地分支测试。官方检查仅覆盖主证明 proofs/oeis-a308394.R1.H1.lean。其他两份证明是同一分支的备选实现，不参与主测试。scripts/explore.py 为探索代码。

[原始提交](https://github.com/lefttosolve2/open-math-agents/pull/322003) · [官方日志](https://github.com/lefttosolve2/open-math-agents/actions/runs/50484255493/job/155772764775)
原始提交账号 yichixingguang666。声明及归约来自 Left to Solve，详见 LICENSE、NOTICE 及文件署名。数学依据为 Reese Scott, J. Number Theory 44 (1993), Theorem 3。

## 本机快速复验
如已备好匹配的 OMA 缓存，在本目录执行 `python -X utf8 verify_cached.py`。可将 formal-conjectures 的绝对目录作为首个参数传入。脚本检查 Lean 和 Mathlib 版本、从临时目录编译主证明与分支测试，并检查两条公理输出。没有缓存时请按上方 Lake 路径准备。


文献与数据来源包括 [OEIS A308394](https://oeis.org/A308394) 和 [Reese Scott, J. Number Theory 44 (1993), Theorem 3](https://homepage.villanova.edu/robert.styer/ReeseScott/Reese1993Paper.pdf#page=5)。这里展示已有数学思路的 Lean 形式化和复核过程。
