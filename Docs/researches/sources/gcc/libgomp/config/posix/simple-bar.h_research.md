# Research: sources/gcc/libgomp/config/posix/simple-bar.h

## Purpose
Wraps the full POSIX barrier implementation in a reduced API suitable for thread-pool synchronization.

## Important APIs/Data Structures
- `gomp_simple_barrier_t` contains a single `gomp_barrier_t`.
- Inline helpers: `gomp_simple_barrier_init`, `gomp_simple_barrier_reinit`, `gomp_simple_barrier_destroy`, `gomp_simple_barrier_wait`, `gomp_simple_barrier_wait_last`.

## Control Flow
- Every helper simply forwards to the matching full barrier operation in `bar.h`/`bar.c`.

## Dependencies
- Includes `bar.h`.

## Integration Points
- Used by generic team/thread-pool code that only needs plain rendezvous semantics rather than the complete team-barrier API.

## Risks
- Because it is just a wrapper, any barrier semantic changes in the full implementation propagate here automatically.

## Test/Build Signals
- Build signal is straightforward header compilation.
- Runtime signal comes from thread-pool synchronization tests that use the simple-barrier wrapper.
