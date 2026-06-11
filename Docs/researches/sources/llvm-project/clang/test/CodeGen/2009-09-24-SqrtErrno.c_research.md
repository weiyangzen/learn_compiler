# Research: sources/llvm-project/clang/test/CodeGen/2009-09-24-SqrtErrno.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2009-09-24-SqrtErrno.c`
Purpose: ensures `-fmath-errno` prevents replacement of `sqrtf` with `llvm.sqrt` or `readonly` assumptions. Key function is `foo(float X)` calling declared `sqrtf`.
