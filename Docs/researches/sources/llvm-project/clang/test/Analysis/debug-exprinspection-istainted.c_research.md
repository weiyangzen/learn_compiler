# Research: sources/llvm-project/clang/test/Analysis/debug-exprinspection-istainted.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/debug-exprinspection-istainted.c`
Validates debug taint-inspection intrinsics. `scanf` taints `buf`, `clang_analyzer_isTainted*` should reflect that change, and misuse of the multi-argument helper should itself trigger a checker-API warning.
