# Research: sources/gcc/libgfortran/intrinsics/rand.c

## Purpose
This file implements the legacy `IRAND`, `RAND`, and `SRAND` intrinsics using a simple Park-Miller multiplicative congruential generator preserved for g77 compatibility.

## Important APIs/Data Structures
State is held in the global `rand_seed` guarded by `rand_seed_lock`. Exports are `PREFIX(srand)`, `irand`, and `PREFIX(rand)`. Constants `GFC_RAND_A`, `GFC_RAND_M`, and `GFC_RAND_M1` define the generator.

## Control Flow
`srand_internal` normalizes zero seeds to a fixed fallback. `PREFIX(srand)` sets the seed under a mutex. `irand` interprets its optional argument as either “next value”, “reset to system-dependent sequence”, or “reseed with this value”, then advances the LCG once and returns the new integer state. `PREFIX(rand)` calls through the same generator and converts the resulting integer into a `REAL(4)` in `[0,1)`, with bit masking chosen according to the floating-point radix.

## Dependencies
It depends on `libgfortran.h`, `<gthr.h>`, and compile-time radix/digits macros for `REAL(4)`.

## Integration Points
This file is intentionally separate from `random.c`; it preserves older weak-quality RNG semantics for compatibility while `RANDOM_NUMBER` and `RANDOM_SEED` use a different generator.

## Risks
The file explicitly documents that the generator should not be used for anything serious. It is process-global, low-period, and only returns `REAL(4)` in the floating variant. Compatibility constraints likely outweigh opportunities to improve quality.

## Test/Build Signals
Tests should verify deterministic sequences for known seeds, behavior of the special `irand` arguments, mutex-safe access, and the expected output range for `RAND`.
