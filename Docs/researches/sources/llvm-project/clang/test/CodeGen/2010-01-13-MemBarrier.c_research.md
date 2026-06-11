# Research: sources/llvm-project/clang/test/CodeGen/2010-01-13-MemBarrier.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2010-01-13-MemBarrier.c`
Purpose: verifies `__sync_lock_test_and_set` lowers to `atomicrmw xchg ... seq_cst`. Key function is `t(uint32_t *ptr, uint32_t val)`.
