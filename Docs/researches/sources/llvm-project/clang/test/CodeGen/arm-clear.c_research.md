# Research: sources/llvm-project/clang/test/CodeGen/arm-clear.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-clear.c`
Purpose: smoke-tests lowering of `__clear_cache(ptr, ptr2)` on ARM Darwin. The checks are intentionally minimal, verifying the builtin remains in IR with pointer loads visible rather than disappearing too early. Risk is mostly regression in builtin expansion or signature handling.
