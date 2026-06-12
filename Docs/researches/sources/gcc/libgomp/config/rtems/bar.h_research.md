# Research: sources/gcc/libgomp/config/rtems/bar.h

## Purpose
Defines the RTEMS barrier structure and inline state transitions, closely mirroring the Linux barrier but using RTEMS futex control storage.

## Important APIs/Data Structures
- `gomp_barrier_t` contains cacheline-aligned `total`, `generation`, `_Futex_Control futex`, `awaited`, and `awaited_final`.
- Inline helpers cover init, reinit, destroy, wait-start, final-wait-start, task flags, completion tests, and `gomp_team_barrier_done`.
- Flag constants use the standard `BAR_*` layout.

## Control Flow
- `gomp_barrier_wait_start` and `gomp_barrier_wait_final_start` atomically decrement the respective awaited counters and mark the last thread.
- `gomp_barrier_init` also initializes the embedded RTEMS futex object.
- Completion logic is generation-based with wraparound handling, just like Linux/NVPTX.

## Dependencies
- Includes `<sys/lock.h>`.
- Expects out-of-line implementations from `bar.c`.

## Integration Points
- Backing type for RTEMS barrier operations and simple barrier wrappers built on top of them.

## Risks
- Cacheline alignment comments show performance sensitivity to false sharing.
- The embedded `_Futex_Control` ties the algorithm to RTEMS's lock subsystem and must be initialized exactly once.

## Test/Build Signals
- Build signal is successful use of RTEMS synchronization types.
- Runtime signal is stable barrier behavior under repeated generations and final barriers.
