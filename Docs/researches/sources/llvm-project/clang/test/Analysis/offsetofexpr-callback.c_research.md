# Research: sources/llvm-project/clang/test/Analysis/offsetofexpr-callback.c

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/offsetofexpr-callback.c`
Purpose: `debug.AnalysisOrder` smoke test ensuring pre/post statement callbacks fire for `OffsetOfExpr`. Important dependency is `offsetof` from the simulated system header; integration role is callback ordering rather than semantic analysis.
