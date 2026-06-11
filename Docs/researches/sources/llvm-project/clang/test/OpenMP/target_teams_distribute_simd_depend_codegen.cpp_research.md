# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_depend_codegen.cpp

Source group: `group-005965-c9ae7e3d6e5f`
Grouped report: `Docs/researches/groups/group-005965-c9ae7e3d6e5f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_depend_codegen.cpp`
- Purpose: codegen test for `depend` plus `device`, `if`, `nowait`, and `firstprivate` on `target teams distribute simd`, with OpenMP 4.5 vs 5.0 ABI differences and host/device compilation modes.
- Important symbols/configuration: template `TT<tx,ty>` is incidental; core logic is in `foo(int n)`, which creates three directives:
  - blocking target task with `depend(in/out)` and explicit `device(global + a)`,
  - `nowait` target task with `depend(inout)` and `if(a)`,
  - `if(0)` path with `firstprivate(global)` and `depend(out:global)`.
  Checks distinguish OMP45 vs OMP50 mapping arrays and task allocation sizes.
- Dependencies: OpenMP task/offload runtime entrypoints such as `__kmpc_omp_task_alloc`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskwait_deps_51`, and `__tgt_target_kernel`; target-device checks depend on host IR registration.
- Integration role: validates that combined target regions lower as OpenMP tasks with dependency records, capture the computed device ID into task payloads, and call the correct host fallback helper when offload fails.
- Risks: ABI-fragile across OpenMP runtime struct layout, task payload size, pointer width, and OpenMP-version-specific captured argument order; checks around field offsets (`i32 0, i32 2/3/4`) are especially brittle.
- Study notes: valuable for understanding that `depend` on `target` lowers through task machinery rather than only direct `__tgt_*` calls, and for seeing how OpenMP 5.0 added extra captured/mapping state relative to 4.5.
