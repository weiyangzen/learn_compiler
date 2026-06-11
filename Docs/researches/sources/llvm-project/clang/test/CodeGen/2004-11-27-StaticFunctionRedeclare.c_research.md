# Research: sources/llvm-project/clang/test/CodeGen/2004-11-27-StaticFunctionRedeclare.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-11-27-StaticFunctionRedeclare.c`
Purpose: checks local redeclaration of a static function name does not create unresolved external references. Important symbols are `static int func();`, inner `int func(void);`, `foo(func);`, and `CHECK` for internal `@func`; integration is scope/linkage merging.
