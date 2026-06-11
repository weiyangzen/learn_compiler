# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_depend_codegen.cpp

Source group: `group-005932-d6c141bab028`
Grouped report: `Docs/researches/groups/group-005932-d6c141bab028_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_depend_codegen.cpp`
- Purpose: host/device IR regression test for `depend(...)`, `device(...)`, `nowait`, and `if(target: ...)` lowering on `target parallel`.
- Important symbols/configuration: `RUN:` matrix spans 32/64-bit host triples, target-device compilation with host IR handoff, and `-fopenmp-simd` negatives; function `foo(int n)` has three regions covering blocking depend, asynchronous target task with conditional path, and `if(0)` host fallback.
- Important symbols/configuration: checks inspect `__kmpc_omp_task_alloc`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskwait_deps_51`, `__tgt_target_kernel`, helper fallbacks `[[HVT0]]`..`[[HVT2]]`, and task-entry thunks `[[TASK_ENTRY*]]`.
- Dependencies: depends on libomp task ABI, Clang’s lowering of dependence objects/array sections, device-id capture, host fallback thunks, and pointer-size-specific task layout (`CHECK-32`/`CHECK-64`).
- Integration role: validates that `target parallel` with dependencies becomes either a blocking taskwait path or a target task submission path, with correct captured arguments and fallback execution when offloading fails or is skipped.
- Risks/study notes: ABI-sensitive and architecture-width-sensitive; a strong reference for how target offload is represented as OpenMP tasks rather than direct calls.
