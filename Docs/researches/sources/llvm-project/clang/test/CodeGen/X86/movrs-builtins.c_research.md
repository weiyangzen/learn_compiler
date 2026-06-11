# Research: sources/llvm-project/clang/test/CodeGen/X86/movrs-builtins.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/movrs-builtins.c`
Purpose: tests scalar MOVRS and prefetch-rs intrinsics for the base `+movrs` feature. Important symbols are `_movrs_i{8,16,32,64}` lowering to `llvm.x86.movrs{q,h,s,d}i`-style intrinsics and `_m_prefetchrs` lowering to `llvm.x86.prefetchrs`. Integration role: validates the non-AVX10 scalar API layer in `<immintrin.h>`/`<x86intrin.h>`. Risk/study note: unlike the AVX10 files, these are direct scalar builtins with minimal wrapper logic.
