# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_firstprivate_codegen.cpp

Source group: `group-005903-e9d223d7512c`
Grouped report: `Docs/researches/groups/group-005903-e9d223d7512c_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_firstprivate_codegen.cpp`
- Purpose: LLVM IR/codegen regression test for `firstprivate` on `parallel master taskloop simd`, including full OpenMP lowering and the `-fopenmp-simd` fallback path.
- Important symbols/configuration: template `S<T>` supplies non-trivial constructors/destructor so the test can observe copy construction and destruction of firstprivate class objects and arrays. `tmain<T>()`, `main()`, lambda (`LAMBDA`), blocks (`BLOCKS`), and VLA/array mode (`ARRAY`) cover multiple capture forms. `RUN:` lines emit LLVM IR, PCH round-trips, and use `FileCheck` with many prefixes.
- Dependencies: Clang OpenMP lowering, LLVM IR generation, Darwin x86_64 target, runtime entry points such as `__kmpc_fork_call`, `__kmpc_master`, `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, plus helper functions `.omp_task_entry`, `.omp_task_dup`, `.omp_task_destructor`, and `.omp_task_privates_map`.
- Integration role: verifies that true OpenMP mode emits task allocation, captured shared context, firstprivate storage inside task-private structs, copy/destructor hooks, and task duplication support; verifies that `-fopenmp-simd` lowers only to a local SIMDized loop without task/runtime calls.
- Risks covered: alignment preservation (`t_var` with `aligned(128)`), array/class copy construction, destructor ordering for arrays and objects, threadprivate/static capture handling, lambda/block capture mapping, and distinction between task-based lowering vs SIMD-only lowering.
- Study notes: the comments before the `CHECK` blocks explain the intended lowering pipeline clearly. The most useful comparison is `CHECK` vs `SIMD-ONLY*`: full OpenMP creates task/runtime machinery, while SIMD-only directly expands the loop and firstprivate copies in the current function.
