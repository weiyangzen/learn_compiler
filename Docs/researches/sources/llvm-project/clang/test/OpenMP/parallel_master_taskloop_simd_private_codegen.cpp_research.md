# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_private_codegen.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_private_codegen.cpp`
- Purpose: LLVM IR regression test for `#pragma omp parallel master taskloop simd private(...)`, covering normal codegen plus lambda, blocks, template, PCH, and VLA/array cases.
- Important symbols/configuration: helper template `S<T>` supplies non-trivial ctor/dtor behavior; `tmain<T>()` and `main()` build private scalars, arrays, and class objects; preprocessor modes `LAMBDA`, `BLOCKS`, `ARRAY`, `HEADER` select distinct capture/codegen paths. `SIMD-ONLY0-NOT: {{__kmpc|__tgt}}` asserts that `-fopenmp-simd` must not lower to runtime tasking.
- Dependencies: depends on Clang OpenMP lowering to emit `__kmpc_master`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, destructor callbacks, duplicate-task init callbacks, and private-mapping helpers. Uses FileCheck heavily to pin IR layout types, task object sizes, ctor/dtor order, and capture structure contents.
- Integration role: validates that private variables for taskloop-simd are materialized in task private storage rather than shared captures, and that nested lambdas/blocks interact correctly with privatized globals/statics. Also covers array-section-like VLA/private handling in `array_func`.
- Risks: brittle against intentional IR layout/runtime ABI refactors because it checks concrete struct shapes, field positions, and allocation sizes. Template instantiations for `double` and `int` duplicate many assertions, so any lowering change can cause wide test churn.
- Study notes: focus on the `PRIVATES_*` and `KMP_TASK_*` type expectations, the separate map/dup/destructor helper functions, and the contrast between full OpenMP and `-fopenmp-simd` no-runtime behavior.
