# Research: sources/llvm-project/clang/test/Analysis/inlining/analysis-order.c

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inlining/analysis-order.c`
Purpose: verifies analysis scheduling/reporting order when a function is both top-level analyzed and previously inlined. Important symbols are `test1` and `test2`, and `FileCheck` expects progress output `test2 -> test1 -> test2`, proving `test1` is not redundantly reanalyzed because of inlining. Dependency is `core.builtin.NoReturnFunctions` plus `-analyzer-display-progress`. Study note: this is a worklist/orchestration regression, not a semantic checker test.
