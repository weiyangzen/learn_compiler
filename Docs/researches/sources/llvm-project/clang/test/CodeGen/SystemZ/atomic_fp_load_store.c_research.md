# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/atomic_fp_load_store.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/atomic_fp_load_store.c`
Purpose: Ensures atomic floating-point loads/stores remain typed as FP atomics in IR instead of being cast through integers. Important symbols are `_Atomic` globals/pointers over `float`, `double`, and `long double`, with parallel volatile and non-volatile variants across `fun0`..`fun11_vol`. Integration role is correctness of C11 atomic lowering for FP types, which is ABI- and optimization-visible. Risk/study note: the checks are shape-based and do not test lock-free lowering or runtime atomic guarantees.
