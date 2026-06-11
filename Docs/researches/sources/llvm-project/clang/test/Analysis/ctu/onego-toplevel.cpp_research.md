# Research: sources/llvm-project/clang/test/Analysis/ctu/onego-toplevel.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/onego-toplevel.cpp`
Purpose: regression for one-go CTU scheduling. It builds a foreign AST/PCH plus `externalDefMap.txt`, analyzes `c()` with `experimental-enable-naive-ctu-analysis=true` and `ctu-phase1-inlining=none`, and checks that `b()` is still re-run as a top-level node so its division-by-zero warning is not lost after discovery through another TU.
