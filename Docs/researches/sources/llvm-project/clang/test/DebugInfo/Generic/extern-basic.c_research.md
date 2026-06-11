# Research: sources/llvm-project/clang/test/DebugInfo/Generic/extern-basic.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-basic.c`
Purpose: checks referenced external globals and function pointers on BPF get declaration-only `DIGlobalVariable` entries with correct types. Important symbols are `ch`, `ch2`, `foo`, and tests `test/test2/test3`. Integration is emission of extern declarations only when used; risk is declaration dedup/type-shape regressions.
