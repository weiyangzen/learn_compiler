# Research: sources/llvm-project/clang/test/Analysis/exploration_order/noexprcrash.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/exploration_order/noexprcrash.c`
- Purpose: compares `unexplored_first` vs `dfs` path exploration on a problematic GNU `?:` expression.
- Important symbols: typedef `b`, function `c`, `clang_analyzer_eval(x)`.
- Integration/risk notes: verifies no crash and documents strategy-dependent imprecision; this is both a robustness and exploration-order sensitivity test.
