# Research: sources/llvm-project/clang/test/CodeGen/2003-08-30-AggregateInitializer.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-08-30-AggregateInitializer.c`
Purpose: checks initialization of a struct containing bitfields, nested struct, array, and trailing bitfield. Important symbol is global `struct foo F = { 1, { 7 }, { 123 } , 1 };`; risk is constant layout packing.
