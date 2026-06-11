# Research: sources/llvm-project/clang/test/DebugInfo/Generic/enum-case-val.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/enum-case-val.c`
Purpose: ensures enum constants referenced only in `switch case` labels still produce proper `DIEnumerator` metadata, including through implicit casts. Important symbols are anonymous enums `{A=1}` and `{B=2}`, plus `func1/func2`. Integration is debug-type retention for case-label constants; risk is enum-type pruning regressions.
