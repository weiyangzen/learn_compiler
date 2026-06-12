# Research: sources/gcc/libgomp/config/accel/pool.h

## Purpose
This header provides the accelerator-specific thread-pool hooks for targets that run with a fixed set of pre-started worker threads.

## Important APIs/Data Structures
The API is just the inline pair `gomp_get_thread_pool` and `gomp_release_thread_pool`, both operating on `struct gomp_thread` and `struct gomp_thread_pool`.

## Control Flow
`gomp_get_thread_pool` simply returns `thr->thread_pool`, ignoring the requested thread count because the pool already exists. `gomp_release_thread_pool` is a no-op because pool ownership is static on this target.

## Dependencies
It depends on `libgomp.h` for the thread and pool structures.

## Integration Points
Generic team-management code includes this header to adapt pool acquisition/release semantics to accelerator execution, where there is no host-style dynamic worker creation.

## Risks
The implementation assumes a permanently provisioned pool. Any future target that needs dynamic worker growth cannot reuse this header unchanged.

## Test/Build Signals
Signals include correct compilation of team code and successful reuse of a pre-created pool across nested or repeated target-team launches.
