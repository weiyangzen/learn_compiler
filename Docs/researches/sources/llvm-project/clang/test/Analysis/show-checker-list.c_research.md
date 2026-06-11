# Research: sources/llvm-project/clang/test/Analysis/show-checker-list.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/show-checker-list.c`
Purpose: checks checker-list presentation for stable, alpha, and developer visibility modes. Important configuration is the matrix of `-analyzer-checker-help*` flags and `CHECK-*` prefixes around `core.DivideZero`, `debug.ConfigDumper`, and hidden alpha checkers like `alpha.cplusplus.IteratorModeling`. Integration role is CLI/help surface stability; risk is mostly naming/category drift.
