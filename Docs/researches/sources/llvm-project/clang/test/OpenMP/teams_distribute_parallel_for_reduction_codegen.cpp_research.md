# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_reduction_codegen.cpp

Source group: `group-005998-c3e11c9b2af3`
Grouped report: `Docs/researches/groups/group-005998-c3e11c9b2af3_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_reduction_codegen.cpp`
Purpose: IR regression test for `#pragma omp target` + `teams distribute parallel for reduction` lowering, including template instantiation and lambda-capture cases. It checks both normal OpenMP and `-fopenmp-simd` behavior, plus PCH replay, across `powerpc64le` and `i386` offload targets.

Important symbols/configuration: `tmain<T>()`, `main()`, `LAMBDA`, static `sivar`, and the generated check prefixes `CHECK1`, `CHECK3`, `CHECK9`. The RUN lines deliberately vary target triple, pointer width, and mode so the FileCheck patterns can validate ABI-sensitive differences such as `i64` vs `i32` capture/storage, `llvm.memcpy` width, and outlined-function signatures.

Dependencies/integration: Depends on Clang’s OpenMP codegen pipeline, target offloading lowering, and runtime ABI symbols such as `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_reduce_nowait`, and `__kmpc_end_reduce_nowait`. Integration-wise, this is a front-end/codegen guard that the combined construct is lowered into the expected offload wrapper, teams outlined region, nested parallel outlined region, and per-level reduction combiner functions.

Risks/study notes: The checks are intentionally brittle because they pin exact IR structure, reduction-list layout, map arrays, and fallback host execution when offload launch fails. `-fopenmp-simd` runs assert absence of `__kmpc`/`__tgt` calls, so this file also protects against accidentally enabling full runtime lowering in SIMD-only mode. The test is about lowering shape, not program semantics: both `main` and `tmain` return zero/default values, while the reduction variables exist only to force code generation.
