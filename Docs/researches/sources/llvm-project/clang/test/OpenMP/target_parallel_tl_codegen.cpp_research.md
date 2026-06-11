# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_tl_codegen.cpp

Source group: `group-005940-43c13c4ee84b`
Grouped report: `Docs/researches/groups/group-005940-43c13c4ee84b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_tl_codegen.cpp`
- Purpose: regression test that `thread_limit` on `target parallel` is applied in the generated task entry before the offloading function runs.
- Important symbols/configuration: single function `thread_limit_target_parallel()` with OpenMP 5.1, and checks around `.omp_task_entry.` plus `__kmpc_set_thread_limit(..., 2)`.
- Dependencies/integration: validates host-side task-based offload launching, not device kernel contents; the target outlined region itself is empty, making ordering the main assertion.
- Risks/study notes: brittle to task-lowering refactors because the test encodes exact sequencing; useful study point is that `target parallel` here is launched through an OpenMP task wrapper rather than direct inline execution.
