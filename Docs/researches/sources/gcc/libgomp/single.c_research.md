# Research: sources/gcc/libgomp/single.c

## Purpose
This file implements the OpenMP `single` construct in libgomp, covering both the plain form and the `copyprivate` variant.

## Important APIs/Data Structures
- `GOMP_single_start`: decides whether the current thread executes a plain `single` region.
- `GOMP_single_copy_start`: coordinates entry for `single copyprivate`, returning `NULL` for the executing thread and the shared copyprivate payload for followers.
- `GOMP_single_copy_end`: publishes the copyprivate value and releases waiting team members.
- Uses `struct gomp_thread`, `struct gomp_team`, `thr->ts.work_share`, and `team->barrier`.

## Control Flow
- `GOMP_single_start` has two implementations:
  - with `HAVE_SYNC_BUILTINS`, it increments the thread-local `single_count` and uses CAS against `team->single_count` so exactly one team thread wins
  - without sync builtins, it falls back to generic work-share startup/teardown and treats the winner as the single executor
- `GOMP_single_copy_start` always uses the work-share path:
  - the first thread initializes the work-share and returns `NULL`
  - followers wait at the team barrier, read `thr->ts.work_share->copyprivate`, then leave via `gomp_work_share_end_nowait`
- `GOMP_single_copy_end` is called only by the winning thread. It stores the data pointer in `copyprivate`, wakes the other threads via the barrier, and ends the work-share region.

## Dependencies
- `libgomp.h` for thread/team lookup, work-share helpers, and team barriers.
- Optional `HAVE_SYNC_BUILTINS` support for the faster CAS-based plain-single path.

## Integration Points
- Called by compiler-lowered OpenMP `single` constructs.
- Shares work-share infrastructure with loop/sections constructs for the `copyprivate` path and the no-sync-builtin fallback.
- Synchronizes with the team barrier so follower threads see the published `copyprivate` pointer before leaving the construct.

## Risks
- The optimized plain-single path depends on `single_count` bookkeeping staying consistent between threads and team state.
- `copyprivate` correctness relies on the barrier ordering around `thr->ts.work_share->copyprivate`.
- The optimized and fallback implementations of plain `single` must remain behaviorally equivalent even though they use different machinery.

## Test/Build Signals
- `HAVE_SYNC_BUILTINS` changes the implementation shape and is an important configuration dimension.
- There are no local assertions or tests in the file; main validation comes from OpenMP `single` and `copyprivate` runtime tests.
- The use of the team barrier in `copyprivate` is the key runtime synchronization signal to watch in concurrent tests.
