# Research: sources/llvm-project/clang/test/CodeGen/2006-01-16-BitCountIntrinsicsUnsigned.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2006-01-16-BitCountIntrinsicsUnsigned.c`
Purpose: ensures `__builtin_clz` lowers to `llvm.ctlz.i32` for both signed and unsigned argument types. Key functions are `t2` and `t1`.
