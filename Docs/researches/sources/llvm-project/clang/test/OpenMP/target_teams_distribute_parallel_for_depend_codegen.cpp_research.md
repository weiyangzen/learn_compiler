# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_depend_codegen.cpp

Source group: `group-005949-8c9c21cb8e68`
Grouped report: `Docs/researches/groups/group-005949-8c9c21cb8e68_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_depend_codegen.cpp`
- Purpose: ABI/codegen regression for `depend`, `device`, `if(target:...)`, `nowait`, and `firstprivate` on `target teams distribute parallel for`.
- Important symbols/configuration: `foo(int n)` contains three target regions; helper template `TT<tx,ty>`, globals `global`/`plocal`, and FileCheck helper names `HVT0/HVT1/HVT2`, `TASK_ENTRY*`, `TT`, `ENTTY`. Runs cover host IR, target-device IR, 32/64-bit, PCH, and `-fopenmp-simd`.
- Dependencies: OpenMP runtime task/offload APIs such as `__kmpc_omp_task_alloc`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_taskwait_deps_51`, `__kmpc_omp_task_with_deps`, `__tgt_target_kernel`; host bitcode is reused for target-device compilation.
- Integration role: verifies that dependent target regions lower as tasks with captured device ids and dependence records, and that both offloaded and host-fallback paths are emitted correctly.
- Risks: very brittle to struct-size, field-order, and pointer-width changes; target-task allocation sizes and dependence record layouts are ABI-sensitive. Negative `SIMD-ONLY` checks also make this file sensitive to accidental runtime emission.
- Study notes: follow the first region for blocking dependence lowering, the second for `nowait` plus `if(target:a)` split paths, and the third for forced host execution with `if(0)`.
