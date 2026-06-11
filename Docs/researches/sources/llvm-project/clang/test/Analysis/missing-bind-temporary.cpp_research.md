# Research: sources/llvm-project/clang/test/Analysis/missing-bind-temporary.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/missing-bind-temporary.cpp`
Purpose: verifies CFG emission and destructor execution around `BindTemporary` nodes for temporary assignment/aggregate initialization, including templated cases. Important configuration is `debug.DumpCFG` plus `core,debug.ExprInspection`; the three variants distinguish normal construction from aggregate initialization unsupported by the analyzer. Risk/study note: `variant_2` is explicitly a known limitation where aggregate initialization prevents correct destructor modeling and yields `UNKNOWN`.
