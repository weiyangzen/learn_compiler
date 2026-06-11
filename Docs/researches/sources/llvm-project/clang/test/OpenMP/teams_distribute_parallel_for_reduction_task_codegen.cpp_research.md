# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_reduction_task_codegen.cpp

Source group: `group-005998-c3e11c9b2af3`
Grouped report: `Docs/researches/groups/group-005998-c3e11c9b2af3_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_reduction_task_codegen.cpp`
Purpose: codegen regression test for task reductions inside `target teams distribute parallel for`, specifically `reduction(task, +: argc, argv[0:10][0:argc])` with nested `#pragma omp task in_reduction(...)`.

Important symbols/configuration: `main(int argc, char **argv)` is the only source-level entry, but the checks validate a large generated lowering surface: offload entry `__omp_offloading..._main_l16`, teams and parallel outlined functions, `.omp_task_entry.`, `.omp_task_privates_map.`, and multiple reduction helpers `.red_init*` / `.red_comb*`. The RUN lines include `-fexceptions -fcxx-exceptions`, PCH replay, and `-fopenmp-simd` negative coverage.

Dependencies/integration: Depends on OpenMP runtime task-reduction APIs and task creation APIs: `__kmpc_fork_teams`, `__kmpc_taskred_modifier_init`, `__kmpc_task_reduction_modifier_fini`, `__kmpc_omp_task_alloc`, `__kmpc_omp_task`, `__kmpc_task_reduction_get_th_data`, plus normal loop scheduling/reduction calls. It also exercises array-section lowering for `argv[0:10][0:argc]`, including VLA-sized temporary storage, byte-count calculation, explicit init/combine functions for array-section reductions, and atomic bytewise combine in one reduction path.

Risks/study notes: This is highly ABI-sensitive and intentionally exact: pointer arithmetic, stack save/restore, task private mapping, reduction descriptor arrays, and byte-level array combination are all asserted. A key study point is that task reduction lowering introduces two layers of reduction handling: per-task registration via `__kmpc_taskred_modifier_init` and final team/parallel reduction via `__kmpc_reduce_nowait`. The `-fopenmp-simd` runs again ensure none of this runtime/offload machinery appears when only SIMD mode is enabled.
