# Research: sources/llvm-project/clang/test/CodeGen/2002-12-15-StructParameters.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-12-15-StructParameters.c`
Purpose: ABI smoke for passing a small struct by value after taking its address locally. Important symbols are `compile_stack_type`, `foo(&CST)`, and `bar(CST, 12);`; risk is by-value struct lowering.
