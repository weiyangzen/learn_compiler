# Research: sources/gcc/libgomp/parallel.c

## Purpose
This file implements libgomp's core OpenMP parallel-region runtime path. It resolves thread counts, starts and ends teams, handles parallel reductions, supports cancellation queries/actions, and exposes basic OpenMP team/thread inquiry APIs.

## Important APIs/Data Structures
- Parallel-region entrypoints:
  - `gomp_resolve_num_threads`
  - `GOMP_parallel_start`
  - `GOMP_parallel_end`
  - `GOMP_parallel`
  - `GOMP_parallel_reductions`
- Cancellation logic:
  - `GOMP_cancellation_point`
  - `GOMP_cancel`
- Inquiry APIs:
  - `omp_get_num_threads`
  - `omp_get_thread_num`
  - `omp_in_parallel`
  - `omp_get_level`
  - `omp_get_ancestor_thread_num`
  - `omp_get_team_size`
  - `omp_get_active_level`
- Runtime structures referenced directly:
  - `struct gomp_thread`
  - `struct gomp_task_icv`
  - `struct gomp_thread_pool`
  - `struct gomp_team`
  - `struct gomp_taskgroup`
  - `struct gomp_team_state`

## Control Flow
1. `gomp_resolve_num_threads` applies OpenMP thread-selection rules using the current thread's ICVs, nesting level, dynamic-thread setting, optional section count, and team/thread-limit constraints.
2. For nested or over-limit cases it collapses to one thread early; otherwise it may update `thread_pool->threads_busy` atomically or under `gomp_managed_threads_lock`.
3. `GOMP_parallel_start` and `GOMP_parallel` both compute the final thread count and call `gomp_team_start` with a fresh team from `gomp_new_team`.
4. `GOMP_parallel` runs the outlined function on the current thread and then funnels cleanup through `GOMP_parallel_end`.
5. `GOMP_parallel_reductions` additionally registers a reduction taskgroup, launches the team, then destroys the taskgroup semaphore and frees the taskgroup after the region ends.
6. `GOMP_parallel_end` calls `gomp_team_end` and decrements `threads_busy` for contention-group accounting when thread limits are active.
7. Cancellation queries inspect team, workshare, or taskgroup state; active cancellation sets workshare/taskgroup/team flags and may trigger `gomp_team_barrier_cancel`.

## Dependencies
- Internal runtime header:
  - `libgomp.h`
- Core helpers defined elsewhere:
  - `gomp_thread`
  - `gomp_icv`
  - `gomp_dynamic_max_threads`
  - `gomp_team_start`
  - `gomp_new_team`
  - `gomp_team_end`
  - `gomp_parallel_reduction_register`
  - `gomp_sem_destroy`
  - `gomp_team_barrier_cancelled`
  - `gomp_team_barrier_cancel`
  - `gomp_mutex_lock`
  - `gomp_mutex_unlock`
- Uses compile-time conditional synchronization support through `HAVE_SYNC_BUILTINS`.

## Integration Points
- Compiler-generated OpenMP `parallel` code enters through `GOMP_parallel_start`, `GOMP_parallel`, and `GOMP_parallel_reductions`.
- Team and task subsystems must maintain fields such as `active_level`, `max_active_levels_var`, `thread_limit_var`, `work_share_cancelled`, and barrier cancellation state.
- OpenMP user APIs like `omp_get_num_threads` and `omp_get_team_size` are thin wrappers over the thread/team state maintained by the broader runtime.
- Cancellation behavior crosses into tasking and worksharing code via `taskgroup`, team barrier, and workshare flags.

## Risks
- `threads_busy` accounting mixes atomic and lock-based updates depending on build configuration, so mismatches would be hard to diagnose.
- Thread-resolution behavior depends on several interacting ICVs; nested parallelism and accelerator-specific exceptions are easy places for semantic drift.
- Cancellation logic deliberately falls through from taskgroup to parallel cancellation in some cases, so regressions here can affect explicit-task behavior outside simple parallel regions.
- Parallel reductions allocate and destroy taskgroup state manually, which creates cleanup sensitivity around exceptional exits or future refactors.

## Test/Build Signals
- This file is exercised by nearly every OpenMP parallel-region test, especially nested parallelism, `num_threads`, `if`, `thread_limit`, and cancellation cases.
- The presence of public `omp_*` inquiry APIs means ABI-level tests and runtime conformance tests will hit it directly.
- Conditional atomic/lock code paths imply build-time variation across platforms, so portability testing matters in addition to functional coverage.
