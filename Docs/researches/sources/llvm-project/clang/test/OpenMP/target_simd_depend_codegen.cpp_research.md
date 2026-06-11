# Research: sources/llvm-project/clang/test/OpenMP/target_simd_depend_codegen.cpp

Source group: `group-005941-128ad54c7481`
Grouped report: `Docs/researches/groups/group-005941-128ad54c7481_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_simd_depend_codegen.cpp`
Purpose: host/device codegen test for `depend`, `device`, `if`, `nowait`, and fallback behavior on `target simd`. Important symbols are `foo`, global `global`, static `plocal`, runtime calls like `__kmpc_omp_task_alloc`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_taskwait_deps_51`, `__kmpc_omp_task_with_deps`, `__tgt_target_kernel`, and task entry/HVT fallback helpers; integration role is validating that dependences become OpenMP task/depend records and that device IDs and mapped args are captured correctly, with risk in task struct layout and branch-dependent capture packing.
