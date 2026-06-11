# Research: sources/llvm-project/clang/test/OpenMP/target_exit_data_depend_codegen.cpp

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_depend_codegen.cpp`
Purpose: Verifies `target exit data` lowering when `depend(...)` is present, including deferred task creation and dependence-array construction.

Important symbols/configuration: Reuses `%struct.kmp_depend_info`, `ST<T>`, globals `gb/gc`, and VLA `lb[arg]`. The test checks `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskwait_deps_51`, and `__tgt_target_data_end*_mapper`, with map-type constants adjusted for exit semantics (`2`, `8`, etc.).

Dependencies/integration role: Covers the same runtime ABI surface as the enter-data depend test, but against `end_mapper` calls and exit-data map types like `delete` and `from`. It also checks inline-if0 execution paths when the directive is conditional.

Risks/study notes: Exact dependence object construction is verbose and target-size-sensitive, so this file is vulnerable to harmless IR shape churn. It is still one of the clearest visible references for how exit-data dependence edges are materialized before runtime calls.
