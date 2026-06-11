# Research: sources/llvm-project/clang/test/CodeGen/atomic-arm64.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/atomic-arm64.c`
Purpose: checks AArch64 lowering of `__c11_atomic_store` for scalar, pointer, 128-bit pair, and large aggregate cases. Important symbols are atomic globals `a_bool`, `a_float`, `a_pointer`, `a_pointer_pair`, `a_pointer_quad` and functions `test0`-`test4`. Integration role is atomic store IRGen with direct atomic ops vs libcall fallback; risks are wrong width selection, broken indirect aggregate passing, or missing libcall for oversized atomics.
