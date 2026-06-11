# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_reduction_codegen.cpp

Source group: `group-005901-ebd7382feca6`
Grouped report: `Docs/researches/groups/group-005901-ebd7382feca6_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_reduction_codegen.cpp`
- Purpose: codegen regression for task-based `reduction(...)` on `parallel master taskloop`, including scalar, array-section, reference, VLA-backed, and user-declared reduction types.
- Important symbols/config: struct `S`, `#pragma omp declare reduction(+:S:...) initializer(...)`, threadprivate global `a`, local arrays `c[:n]` and `e`, reference `float &d = g`; FileCheck targets PowerPC64LE with debug info enabled.
- Dependencies: libomp task reduction runtime (`__kmpc_taskred_init`, `__kmpc_task_reduction_get_th_data`, `__kmpc_threadprivate_cached`), generated reduction init/combine/fini helpers, and LLVM debug metadata.
- Integration role: validates end-to-end lowering of task reductions for `parallel master taskloop`: building `kmp_taskred_input_t` arrays, initializing per-reduction descriptors, allocating the taskloop task, and accessing thread-local reduction storage in the task body.
- Risks: this is ABI-sensitive and target-sensitive; task reduction descriptors, array-section size math, and debug-info symbol names are all common regression points.
- Study notes: the array-section checks are especially instructive because they show how Clang computes reduction buffer extents from base/end pointers; the repeated `__kmpc_task_reduction_get_th_data` calls show the runtime contract for per-task reduction access.
