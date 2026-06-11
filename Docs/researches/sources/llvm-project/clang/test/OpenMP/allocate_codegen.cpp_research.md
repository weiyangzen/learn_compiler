# Research: sources/llvm-project/clang/test/OpenMP/allocate_codegen.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/allocate_codegen.cpp`
Purpose: verifies runtime lowering for `#pragma omp allocate` using `__kmpc_alloc`/`__kmpc_free`, with allocator IDs flowing into IR for locals and function parameters. Important symbols are global/static allocations, template `foo<T>()`, local `double b` in `main`, and `bar(int,float&)`; `SIMD-ONLY0-NOT` ensures `-fopenmp-simd` does not emit runtime calls. Dependencies are OpenMP runtime ABI, target-specific allocator encoding, PCH replay, and the distinction between full OpenMP and SIMD-only parsing. Risk/study note: checks assume allocation-free handling for globals/statics and runtime allocation only for eligible locals.
