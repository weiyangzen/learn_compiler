# Research: sources/llvm-project/clang/test/CodeGen/Atomics.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/Atomics.c`
- Purpose: broad frontend lowering test for GCC `__sync_*` builtins and a few `__atomic_fetch_{min,max}` builtins on x86_64 Darwin. It covers arithmetic/bitwise RMWs, fetch-vs-op result forms, CAS, test-and-set/release, fence, and memory-order mapping.
- Important symbols/integration: globals of many integer widths including `__int128`, plus functions `test_op_ignore`, `test_fetch_and_op`, `test_op_and_fetch`, `test_compare_and_swap`, `test_lock`, and `test_atomic`. Risks/study notes: `nand` forms are semantically odd and validated via extra IR ops after `atomicrmw nand`; alignment and return extraction from `cmpxchg` are key ABI details.
