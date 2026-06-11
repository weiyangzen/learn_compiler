# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_firstprivate_codegen.cpp

Source group: `group-005900-80cea364f828`
Grouped report: `Docs/researches/groups/group-005900-80cea364f828_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_firstprivate_codegen.cpp`
Purpose: LLVM/Clang codegen test for `#pragma omp parallel master taskloop firstprivate(...)`, covering normal OpenMP lowering and the `-fopenmp-simd` fallback path. It verifies emitted LLVM IR for firstprivate capture, task allocation, task duplication, destructor hookup, lambda/block capture handling, VLA/array cases, and templated/class-type copy semantics.

Important symbols/configuration: `S<T>` is the main copy/destructor probe type; `g` and static `sivar` exercise scalar/volatile/global capture; `tmain<T>()` checks templated firstprivate lowering including `aligned(128)` local `t_var`; `array_func` covers VLA-style parameter passing with `ARRAY`. The file is heavily configuration-driven by `LAMBDA`, `BLOCKS`, `ARRAY`, and by separate `RUN:` lines for `-fopenmp` vs `-fopenmp-simd`, PCH reuse, C++11, and blocks support. IR checks focus on runtime entrypoints such as `__kmpc_fork_call`, `__kmpc_master`, `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, `__kmpc_end_taskgroup`, and generated helpers like `.omp_task_entry`, `.omp_task_privates_map`, `.omp_task_dup`, and task destructors.

Dependencies/integration role: This test sits at the Clang frontend/OpenMP lowering boundary and implicitly depends on Clang’s code generator, OpenMP runtime ABI shapes (`kmp_task_t`-style layouts), LLVM intrinsics (`llvm.memcpy`, `llvm.memset`, `llvm.experimental.noalias.scope.decl`), and FileCheck pattern stability. It integrates parser/semantic behavior with ABI-sensitive IR expectations, especially for class copy construction, array element-wise construction/destruction, and master-region guarded taskloop emission.

Risks: The test is very brittle to IR shape changes, helper naming/layout changes, metadata reshaping, or runtime struct layout adjustments. It also encodes alignment-sensitive expectations (`align 128`, `align 16`, etc.), so backend/frontend lowering refactors can cause churn without semantic regressions. Duplicate firstprivate entries in pragmas are intentional coverage, but they make the scenario dense and harder to reason about.

Study notes: The core pattern is “capture originals into a task object, materialize firstprivate storage in task privates, then map those privates back inside `.omp_task_entry`.” Compare the full OpenMP path with `SIMD-ONLY*`: under `-fopenmp-simd`, directives degrade to ordinary loops with no task runtime calls, which is the main contrast this file documents.
