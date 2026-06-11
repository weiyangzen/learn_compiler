# Research: sources/llvm-project/clang/test/DebugInfo/Generic/macro-info.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/macro-info.c`
Purpose: checks macro-expansion-location attribution for globals and functions differs between new and old behavior. Important macros are `GLOBAL`, `DECL_GLOBAL`, `SAME_ORDER`, `SWAP_ORDER`; checked entities are `global`, `global2`, `global3`, `global4`, and `s()`. Integration is macro source-location accounting for declarations spanning reordered macro expansions; risk is very high line sensitivity.
