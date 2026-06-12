# Research: sources/gcc/libgomp/iter.c

## Purpose
`iter.c` provides the signed-integer work-sharing iteration engines for OpenMP loops and sections. It computes the next chunk of iterations for static, dynamic, and guided schedules.

## Important APIs/Data Structures
- Scheduling helpers: `gomp_iter_static_next`, `gomp_iter_dynamic_next_locked`, `gomp_iter_guided_next_locked`.
- Lock-free variants when atomics are available: `gomp_iter_dynamic_next`, `gomp_iter_guided_next`.
- Consumes `struct gomp_thread`, `struct gomp_team`, and `struct gomp_work_share`, especially fields like `next`, `end`, `incr`, `chunk_size`, `mode`, and `static_trip`.

## Control Flow
- `gomp_iter_static_next` handles two static cases:
  - `chunk_size == 0`: distribute the whole iteration space so each thread usually gets one contiguous block.
  - `chunk_size != 0`: assign fixed-size chunks round-robin using `static_trip` as the per-thread trip counter.
- `gomp_iter_dynamic_next_locked` assumes the caller already holds `ws->lock`, slices off the next chunk, and advances `ws->next`.
- `gomp_iter_dynamic_next` replaces the lock with atomic fetch-add or CAS loops depending on `ws->mode`.
- `gomp_iter_guided_next_locked` and `gomp_iter_guided_next` compute a decreasing chunk size based on remaining work and team width, with a floor at the configured chunk size.

## Dependencies
- Depends on `libgomp.h` and `stdlib.h`.
- Lock-free paths require `HAVE_SYNC_BUILTINS`.
- Correctness depends on `gomp_work_share` layout and mode conventions established elsewhere in the runtime.

## Integration Points
- The higher-level loop runtime in other files uses these helpers after resolving the schedule from clauses or `run-sched-var`.
- Ordered and doacross work-sharing share the same underlying `gomp_work_share` object that these functions advance.

## Risks
- Signed arithmetic on `end`, `next`, and `incr` is subtle, especially for negative increments and near-overflow bounds.
- The atomic fast paths assume only `ws->next` mutates concurrently; changes to the wider work-share protocol would invalidate that assumption.
- `static_trip` state is per-thread and must be reset correctly by the higher-level loop setup.

## Test/Build Signals
- Major build split is locked vs atomic variants under `HAVE_SYNC_BUILTINS`.
- Good runtime tests cover positive and negative increments, degenerate one-thread teams, `chunk_size == 0`, and guided shrinking.
- Failures here usually surface as missed iterations, duplicated iterations, or hangs in parallel loops.
