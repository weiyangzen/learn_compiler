# Research: sources/llvm-project/clang/test/OpenMP/target_enter_data_depend_codegen.cpp

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_depend_codegen.cpp`
Purpose: Verifies codegen for `target enter data` with `depend(...)` clauses, including asynchronous task allocation, explicit dependence objects, and immediate execution paths for conditional tasks.

Important symbols/configuration: Reuses `ST<T>`, `gb`, `gc`, and introduces `%struct.kmp_depend_info` checks plus stack allocations for dependence arrays of sizes 1, 3, 4, and 5. Key runtime calls are `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskwait_deps_51`, `__kmpc_omp_task_begin_if0`, and `__tgt_target_data_begin*_mapper`.

Dependencies/integration role: Covers the boundary between OpenMP semantic dependence info and runtime ABI layout. It checks both simple scalars and array-section dependence expressions, including VLA sizing and pointer-attachment mapping for `gb.b[:3]`.

Risks/study notes: The file is sensitive to exact dependence attribute values (`i8 1` vs `i8 3`), capture layout, and host ABI size differences. It is especially useful for understanding how `nowait depend(...)` becomes a target task and how non-`nowait` paths may force `taskwait_deps_51` plus inline `if0` execution.
