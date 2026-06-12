# Research: sources/gcc/libstdc++-v3/config/cpu/m68k/atomicity.h

## Purpose
Implements several low-level atomic add strategies for m68k, selecting between lock-free compare-and-swap style loops or interrupt/spin-lock based fallbacks depending on CPU capabilities.

## Important APIs/Data Structures
Defines `__exchange_and_add`, `__atomic_add`, and an internal `_Atomicity_lock` structure. The implementation uses inline assembly sequences such as `cas.l`, status-register manipulation, `tas`, and `bset`.

## Control Flow
The file contains multiple target-path implementations keyed by m68k CPU feature macros. On capable processors it uses a retry loop around atomic compare-and-swap instructions. Other paths raise interrupt priority or acquire a byte lock with `tas`/`bset`, update `*__mem`, and then restore state or release the lock. `__atomic_add` either forwards to or mirrors the same sequence without returning the previous value.

## Dependencies
Depends on `<ext/atomicity.h>`, m68k inline assembly support, and target feature macros that describe the available atomic instruction model.

## Integration Points
Selected as the m68k atomicity backend for libstdc++ refcounted internals.

## Risks
This file is architecture-sensitive and easy to get wrong: interrupt-level manipulation, CPU-specific instruction availability, and lock fallback behavior all affect correctness. Different subtarget paths also make portability and maintenance harder than the builtin-based backends.

## Test/Build Signals
Build signal: m68k-target libstdc++ builds. Test signal: successful assembly on the intended CPU variants plus multithreaded/shared-object stress tests are the meaningful checks.
