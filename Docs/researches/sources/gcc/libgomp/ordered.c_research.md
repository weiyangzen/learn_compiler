# Research: sources/gcc/libgomp/ordered.c

## Purpose
This file implements libgomp's ordered-loop synchronization machinery. It covers both classic `ordered` regions for work-sharing loops and the `doacross` dependency mechanism used by ordered loops with dependence vectors, including `long` and `unsigned long long` count variants.

## Important APIs/Data Structures
- Ordered queue management helpers:
  - `gomp_ordered_first`
  - `gomp_ordered_last`
  - `gomp_ordered_next`
  - `gomp_ordered_static_init`
  - `gomp_ordered_static_next`
  - `gomp_ordered_sync`
  - `GOMP_ordered_start`
  - `GOMP_ordered_end`
- Doacross entrypoints:
  - `gomp_doacross_init`
  - `GOMP_doacross_post`
  - `GOMP_doacross_wait`
  - `gomp_doacross_ull_init`
  - `GOMP_doacross_ull_post`
  - `GOMP_doacross_ull_wait`
- Core runtime state accessed through libgomp thread/team structures:
  - `struct gomp_thread`
  - `struct gomp_team`
  - `struct gomp_work_share`
  - `struct gomp_doacross_work_share`
- Synchronization primitives and memory ordering:
  - `gomp_sem_post`
  - `gomp_sem_wait`
  - `__atomic_thread_fence`
  - `__atomic_load_n`
  - `__atomic_store_n`
  - `__sync_synchronize`
  - `cpu_relax`

## Control Flow
1. For classic ordered loops, threads join a circular queue via `gomp_ordered_first`, advance within it via `gomp_ordered_next`, and leave it via `gomp_ordered_last`.
2. Ownership of the ordered region is tracked in `ws->ordered_owner`; semaphores in `team->ordered_release[]` hand off execution to the next eligible team member.
3. Static scheduling uses a simplified handoff path: `gomp_ordered_static_init` seeds thread 0, and `gomp_ordered_static_next` rotates numerically by team id instead of queue position.
4. `gomp_ordered_sync` is the runtime gate for entering an ordered region. It uses an acquire-release fence, checks ownership, and waits on the calling thread's release semaphore if necessary.
5. For doacross, `gomp_doacross_init` and `gomp_doacross_ull_init` allocate per-workshare tracking storage, optionally flatten multi-dimensional counters into one machine word when bit widths permit.
6. `GOMP_doacross_post` and `GOMP_doacross_ull_post` publish completed iteration coordinates with release ordering.
7. `GOMP_doacross_wait` and `GOMP_doacross_ull_wait` derive the relevant entry from schedule metadata, then spin until the required predecessor state has been observed.

## Dependencies
- Internal headers:
  - `libgomp.h`
  - `doacross.h`
- Runtime helpers from elsewhere in libgomp:
  - `gomp_thread`
  - `gomp_malloc`
  - `gomp_malloc_cleared`
  - semaphore helpers and memory-model macros
- Relies on scheduling enums and fields such as `GFS_STATIC`, `GFS_GUIDED`, `chunk_size`, `chunk_size_ull`, and team/workshare ownership fields defined outside this file.

## Integration Points
- Compiler-emitted OpenMP code reaches this file through `GOMP_ordered_start`, `GOMP_ordered_end`, `GOMP_doacross_post`, and `GOMP_doacross_wait`.
- Loop scheduling code must initialize `struct gomp_work_share` fields consistently before these helpers run.
- Team creation and semaphore allocation elsewhere in libgomp must provide `ordered_release[]`, `ordered_team_ids`, and valid `team_id` assignments.
- The `extra` payload support in doacross initialization allows adjacent runtime components to attach extra per-workshare state behind `struct gomp_doacross_work_share`.

## Risks
- Correctness depends on subtle lock-free and semaphore handoff invariants; the comment in `gomp_ordered_sync` explicitly notes a race argument rather than a lock-based proof.
- The flattening optimization for collapsed loops depends on bit-width calculations being exact; overflow falls back to a wider representation, but that branch is more complex.
- Entry indexing differs by schedule kind and chunk-size mode; mistakes in scheduler metadata would silently break dependency tracking.
- Empty or zero-count dimensions intentionally disable doacross storage, so callers must not invoke wait/post in those cases.

## Test/Build Signals
- This file is central to OpenMP ordered-loop behavior, so ordered, ordered-doacross, and collapsed-loop tests should exercise it heavily.
- Presence of both `long` and `gomp_ull` code paths signals ABI-sensitive test coverage around large iteration spaces.
- Use of explicit fences, atomics, and semaphores suggests concurrency regressions would likely show up only under runtime stress, not simple build checks.
