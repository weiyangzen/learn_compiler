# Research: sources/llvm-project/clang/test/CodeGen/2004-03-09-LargeArrayInitializers.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-03-09-LargeArrayInitializers.c`
Purpose: stress test for efficient lowering of large local constant initializers. Important locals are `XX[1000]`, `S[1000]`, and a very large `array[]`; risk is excessive IR bloat or slow constant materialization.
