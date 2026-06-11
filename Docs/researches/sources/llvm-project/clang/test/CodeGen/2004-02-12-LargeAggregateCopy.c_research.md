# Research: sources/llvm-project/clang/test/CodeGen/2004-02-12-LargeAggregateCopy.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-02-12-LargeAggregateCopy.c`
Purpose: verifies large aggregate assignment becomes `llvm.memcpy`. Important symbols are `struct X { int V[10000]; }; Global1, Global2;`; integration is optimizer-friendly aggregate copy lowering.
