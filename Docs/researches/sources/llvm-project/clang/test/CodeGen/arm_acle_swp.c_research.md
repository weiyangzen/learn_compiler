# Research: sources/llvm-project/clang/test/CodeGen/arm_acle_swp.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm_acle_swp.c`
Purpose: focused test for `__swp` lowering strategy by target generation. The only symbol is `test_swp`; most triples expect `atomicrmw volatile xchg`, but `armv5-none-eabi` expects literal inline asm `swp`. Dependency is `arm_acle.h` and target/triple selection. Integration role: captures the boundary between legacy instruction emission and generic atomic lowering. Risk/study note: target defaults matter here more than source semantics.
