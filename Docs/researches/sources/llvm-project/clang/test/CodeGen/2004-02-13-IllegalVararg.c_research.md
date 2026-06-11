# Research: sources/llvm-project/clang/test/CodeGen/2004-02-13-IllegalVararg.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-02-13-IllegalVararg.c`
Purpose: erroneous/target-sensitive regression ensuring illegal float vararg extraction does not break codegen. Important config is `XFAIL` for arm64-apple; key code uses `__builtin_va_arg(ap, float)`.
