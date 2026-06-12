# Research: sources/gcc/libgo/runtime/yield.c

## Purpose
This file implements tiny scheduling/yield helpers for spin loops and short sleeps. It gives the runtime portable primitives for busy-waiting, yielding to the OS scheduler, and microsecond sleeps.

## Important APIs/data structures
- `runtime_procyield(uint32 cnt)`: spin-wait loop.
- `runtime_osyield(void)`: scheduler yield via `sched_yield`.
- `runtime_usleep(uint32 us)`: sleep implemented with `select`.

## Control flow
`runtime_procyield` iterates `cnt` times, issuing `_mm_pause()` on x86 to reduce spin contention. `runtime_osyield` is a no-split-stack wrapper around `sched_yield`. `runtime_usleep` converts microseconds into a `timeval` and calls `select(0, NULL, NULL, NULL, &tv)`.

## Dependencies
- `config.h`, POSIX scheduling/time headers, and optionally `<xmmintrin.h>` for x86 pause.
- `runtime.h` for exported symbol naming.

## Integration points
- Used by scheduler backoff paths and thread-creation retry logic such as `runtime_newosproc`.
- Provides portable timing primitives to other runtime code without using Go timers.

## Risks
- `select`-based sleeping is coarse and subject to signal interruption.
- Busy-yield counts are heuristic and architecture-dependent.

## Test/build signals
- x86-specific pause support is conditional on `__i386__`/`__x86_64__`.
- Functions are tiny runtime primitives typically exercised indirectly by scheduler contention tests and startup behavior.
