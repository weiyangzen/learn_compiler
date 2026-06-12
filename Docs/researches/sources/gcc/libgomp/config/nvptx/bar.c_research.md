# Research: sources/gcc/libgomp/config/nvptx/bar.c

## Purpose
Implements NVPTX barrier behavior using hardware CTA barrier instructions and task-aware team barrier handling.

## Important APIs/Data Structures
- Public routines: `gomp_barrier_wait`, `gomp_barrier_wait_last`, `gomp_barrier_wait_end`, `gomp_team_barrier_wait`, `gomp_team_barrier_wait_final`, `gomp_team_barrier_wait_cancel`, `gomp_team_barrier_cancel`.
- Uses `gomp_barrier_t` generation/awaited fields and `BAR_*` flags from `bar.h`.
- Reads per-team task state through `struct gomp_thread` and `struct gomp_team`.

## Control Flow
- Plain barriers decrement arrival counts in `bar.h` and, if `BAR_WAS_LAST` is set, reset `awaited` and increment `generation`.
- Hardware synchronization is done with `bar.sync 1, 32 * total`; `bar.arrive` is used for the non-blocking last-waiter variant.
- Team barriers first perform `bar.red.or` on `team->task_count != 0` so all threads agree whether pending tasks exist.
- If tasks are pending, threads loop on `BAR_TASK_PENDING`, calling `gomp_barrier_handle_tasks`, then resynchronize with `bar.sync`.
- Cancellation sets `BAR_CANCELLED` under `team->task_lock` and uses `exit;` to terminate the current thread while satisfying pending barrier waits.

## Dependencies
- Includes `<limits.h>` and `libgomp.h`.
- Depends on `bar.h`, task runtime state, and NVPTX builtins like `__builtin_nvptx_bar_red_or`.

## Integration Points
- Central synchronization primitive for NVPTX team execution and task servicing.
- Interacts directly with the task subsystem through `team->task_count` and `gomp_barrier_handle_tasks`.

## Risks
- Assumes barrier participants are a single CTA and that `32 * bar->total` correctly maps threads to warps.
- Cancellation semantics are GPU-specific and rely on `exit` side effects.
- Task handling at barriers is a major correctness point because NVPTX avoids CPU-style futex wakeup schemes.

## Test/Build Signals
- Build signal is support for NVPTX inline assembly and builtins.
- Runtime signal comes from OpenMP barrier/task tests on device kernels, especially under cancellation.
