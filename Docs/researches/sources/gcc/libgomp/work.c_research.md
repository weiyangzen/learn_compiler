# Research: sources/gcc/libgomp/work.c

## Purpose
Implements core libgomp work-share lifecycle management: allocation, initialization, reuse, teardown, and end-of-construct coordination for team-shared work structures.

## Important APIs/Data Structures
The central data structure is `struct gomp_work_share`, managed per `struct gomp_team` and referenced from `struct gomp_thread`. Key functions are `alloc_work_share`, `gomp_init_work_share`, `gomp_fini_work_share`, `gomp_work_share_start`, `gomp_work_share_end`, `gomp_work_share_end_cancel`, and `gomp_work_share_end_nowait`. Important fields include free-list links, `ordered_team_ids`, `next_ws`, and `threads_completed`.

## Control Flow
`alloc_work_share` first tries the team's cached allocation/free lists, then grows the backing chunk if needed. `gomp_init_work_share` sets up locks, optional ordered-tracking storage, and the next-work-share pointer lock. `gomp_work_share_start` either creates an orphaned work-share for a thread without a team or advances/reuses the next team work-share node. The three end functions then release or recycle the previous work-share with either a full barrier, cancellable barrier, or atomic completion count for `nowait`.

## Dependencies
Depends on `libgomp.h`, team/thread abstractions, barrier helpers, mutex/pointer-lock primitives, optional sync builtins, and team allocation helpers. Ordered-work handling uses alignment-sensitive sizing and may allocate extra storage with `team_malloc`.

## Integration Points
This file sits on libgomp's hot path for OpenMP/OpenACC-style work-sharing constructs. Its free-list reuse strategy, ordered bookkeeping, and barrier handoff directly affect construct startup cost, correctness of ordered regions, and memory reuse across teams.

## Risks
Concurrency correctness is the main risk: races around free-list manipulation, ordered metadata sizing, or barrier-last-thread cleanup would be severe and hard to debug. The code also mixes fast paths, fallback locking paths, and orphaned-construct handling, which increases maintenance complexity.

## Test/Build Signals
There are no direct tests in this file. Build signals are structural: use of `HAVE_SYNC_BUILTINS` and `GOMP_USE_ALIGNED_WORK_SHARES` gates different code paths, so runtime coverage depends on libgomp's broader tests exercising normal, cancellable, and `nowait` work-sharing constructs.
