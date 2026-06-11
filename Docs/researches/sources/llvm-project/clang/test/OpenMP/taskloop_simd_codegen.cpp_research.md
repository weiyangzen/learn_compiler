# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_codegen.cpp

Source group: `group-005982-38e3558d9f95`
Grouped report: `Docs/researches/groups/group-005982-38e3558d9f95_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_codegen.cpp`
- Purpose/config: LLVM IR lowering test for `taskloop simd` across OpenMP 4.5 and newer; simd-only mode must avoid OpenMP runtime emission.
- Important symbols/dependencies: checks `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, task payload bounds/step fields, `priority`, `nogroup`, `grainsize`, `num_tasks`, `collapse`, `simdlen`, `safelen`, and emitted vectorization metadata on task bodies.
- Integration/risk/study notes: important combined-construct bridge between task scheduling and loop-vectorization metadata; main study target is how taskloop bounds are materialized in runtime structs while loop metadata remains attached to the outlined task function.
