# Research: sources/llvm-project/clang/test/CodeGen/2005-01-02-ConstantInits.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2005-01-02-ConstantInits.c`
Purpose: detailed test for constant initializer folding involving offsets, pointer arithmetic, static locals, and array subscripts. Important symbols are `struct X`, globals `i`, `Arr`, static locals `i23`/`X`, functions `test`, `foo`, `foo2`, and extensive IR checks; integration role is frontend constant evaluator plus GEP emission; study note is this is higher-value than many compile-only regressions because it asserts exact IR.
