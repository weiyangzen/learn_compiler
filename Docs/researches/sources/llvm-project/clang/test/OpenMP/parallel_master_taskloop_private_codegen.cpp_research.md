# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_private_codegen.cpp

Source group: `group-005901-ebd7382feca6`
Grouped report: `Docs/researches/groups/group-005901-ebd7382feca6_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_private_codegen.cpp`
- Purpose: IR regression coverage for `private(...)` lowering on `parallel master taskloop`, including scalar/class/array cases, lambdas, Blocks, templates, and SIMD-only no-runtime mode.
- Important symbols/config: template `S<T>`, `tmain<T>()`, `main()`, macro modes `LAMBDA`, `BLOCKS`, `ARRAY`; FileCheck patterns focus on task/private struct layouts, constructor/destructor emission, `.omp_task_privates_map`, `.omp_task_entry`, and duplication helpers.
- Dependencies: Clang OpenMP codegen, LLVM IR intrinsics, and libomp APIs such as `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, `__kmpc_master`; uses Darwin x86_64 target and PCH runs.
- Integration role: verifies that `private` variables are not captured from originals, that task-private storage is default-initialized when needed, and that class-type privates get proper ctor/dtor support across duplicated task chunks.
- Risks: very sensitive to task struct ABI/layout, helper naming, and ctor/dtor strategy; comments explicitly assert absence of some capture/destructor patterns, so refactors can fail negatively.
- Study notes: contrast with the `lastprivate` codegen test: `private` maps only private storage into the task body and lacks final copy-back to original variables; the checks around lambda/block captures show privatization through closure objects rather than globals.
