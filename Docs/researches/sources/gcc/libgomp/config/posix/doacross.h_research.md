# Research: sources/gcc/libgomp/config/posix/doacross.h

## Purpose
Provides the generic POSIX spin-wait implementation for OpenMP doacross dependencies.

## Important APIs/Data Structures
- `cpu_relax()` is a compiler barrier.
- `doacross_spin(unsigned long *addr, unsigned long expected, unsigned long cur)` busy-waits until a dependency counter exceeds the expected value.

## Control Flow
- The loop repeatedly issues `cpu_relax`, atomically reloads `*addr` with relaxed ordering, and returns once `cur > expected`.
- There is no sleeping or backoff beyond the inline FIXME comment.

## Dependencies
- Includes `libgomp.h` and `<errno.h>`.

## Integration Points
- Used by generic doacross support on POSIX-like host targets that do not supply a more specialized implementation.

## Risks
- Pure spinning can waste CPU time on long dependency gaps.
- The FIXME acknowledges missing adaptive backoff based on distance from the expected value.

## Test/Build Signals
- Build signal is trivial header compilation.
- Runtime signal is ordered-loop correctness under OpenMP doacross tests.
