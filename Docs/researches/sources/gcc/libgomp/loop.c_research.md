# Research: sources/gcc/libgomp/loop.c

## Purpose
Implements libgomp's signed-`long` worksharing loop runtime for OpenMP-style `for`/`do` constructs. It owns loop setup, runtime schedule selection, ordered/doacross variants, task reduction registration, and the `GOMP_parallel_loop_*` entry points that pre-create teams and work-share state.

## Important APIs/Data Structures
- `gomp_loop_init`: seeds `struct gomp_work_share` with schedule kind, chunk size, canonicalized bounds, and fast-path overflow mode bits for dynamic scheduling.
- `GOMP_loop_*_start` / `GOMP_loop_*_next`: exported ABI for static, dynamic, guided, runtime, ordered, and doacross loop scheduling.
- `GOMP_parallel_loop_*`: starts a new team with a preinitialized work-share to avoid an extra synchronization inside the loop body.
- `GOMP_loop_end`, `GOMP_loop_end_cancel`, `GOMP_loop_end_nowait`: terminate the work-share with normal, cancellable, or no-wait semantics.
- `struct gomp_work_share`: central mutable loop state, including schedule, chunk size, next iteration, ordered/doacross metadata, and optional reduction bookkeeping.
- `struct gomp_thread` / `struct gomp_team`: provide per-thread task state, current team, and the destination `work_share`.

## Control Flow
- Startup paths (`gomp_loop_static_start`, `gomp_loop_dynamic_start`, `gomp_loop_guided_start`) first call `gomp_work_share_start`; the first arriving thread initializes the shared descriptor, later threads attach to it.
- `GOMP_loop_runtime_start` and `GOMP_loop_start` normalize runtime or clause-level scheduling through `gomp_adjust_sched`, then dispatch to the appropriate iterator path.
- Ordered variants either initialize ordered state up front (`gomp_ordered_static_init`) or hold the work-share lock while taking the first chunk so `gomp_ordered_first` can establish ordering.
- Doacross variants repurpose the loop domain to `0 .. counts[0]-1`, then use `gomp_doacross_init` plus extra `counts[]` dimensions to model dependence coordinates.
- Iteration replenishment flows through `GOMP_loop_runtime_next`, which switches on `work_share->sched` and uses static, dynamic, or guided iterator helpers.
- Parallel loop helpers allocate a team with `gomp_new_team`, initialize `team->work_shares[0]`, start threads with `gomp_team_start`, then optionally run the caller body inline before `GOMP_parallel_end`.

## Dependencies
- `libgomp.h` for core runtime declarations.
- Iterator helpers such as `gomp_iter_static_next`, `gomp_iter_dynamic_next[_locked]`, `gomp_iter_guided_next[_locked]`.
- Work-share lifecycle helpers: `gomp_work_share_start`, `gomp_work_share_init_done`, `gomp_work_share_end*`.
- Ordered/doacross support: `gomp_ordered_*`, `gomp_doacross_init`.
- Task reduction helpers: `gomp_workshare_taskgroup_start`, `GOMP_taskgroup_reduction_register`, `gomp_workshare_task_reduction_register`.
- Thread/team management: `gomp_thread`, `gomp_icv`, `gomp_resolve_num_threads`, `gomp_new_team`, `gomp_team_start`.

## Integration Points
- Compiler-generated OpenMP lowering calls the exported `GOMP_loop_*` symbols directly.
- The runtime schedule path reads `gomp_task_icv::run_sched_var` and `run_sched_chunk_size`, so `omp_set_schedule`-style state feeds directly into these routines.
- Ordered and doacross metadata are stored on the shared work-share object and consumed by other libgomp synchronization code.
- Taskgroup reduction registration ties loop setup to task reduction cleanup paths outside this file.

## Risks
- Arithmetic overflow handling is performance-sensitive and partly heuristic (`ws->mode` fast paths); edge-case loop bounds can easily regress if this logic changes.
- Ordered paths rely on tight lock/ordering sequencing; small changes can deadlock or break ordered semantics.
- `GFS_AUTO` is currently downgraded to static scheduling, so caller expectations of adaptive scheduling are not met here.
- Reduction and `mem` side channels piggyback on work-share setup; mismatched caller expectations would corrupt auxiliary storage or reduction tracking.

## Test/Build Signals
- Contains alias-based ABI exports guarded by `HAVE_ATTRIBUTE_ALIAS`; builds on targets without alias support fall back to wrappers.
- Conditional fast paths depend on `HAVE_SYNC_BUILTINS`; non-atomic builds take lock-based iteration paths and should be covered separately.
- No file-local tests are present; confidence depends on OpenMP loop, ordered, doacross, cancellation, and reduction regression coverage elsewhere in libgomp.
