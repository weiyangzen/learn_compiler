# Research: sources/linux/tools/include/linux/log2.h

## Purpose
Provides integer base-2 logarithm, power-of-two checks, and rounding to powers of two.

## Important APIs/data structures
`__ilog2_u32`, `__ilog2_u64`, `is_power_of_2`, `__roundup_pow_of_two`, `__rounddown_pow_of_two`, `ilog2`, `roundup_pow_of_two`, and `rounddown_pow_of_two`.

## Control flow
Runtime helpers use `fls`/`fls64`. Constant `ilog2` expands to a large ternary chain so it can initialize static data. Rounding helpers use either constant folding or runtime shifts from last-set-bit positions.

## Dependencies
Includes `linux/bitops.h` and `linux/types.h`.

## Integration points
Used by hashtable sizing and any tools code needing kernel-compatible power-of-two arithmetic.

## Risks
Rounding helpers document undefined behavior for zero. The constant macro is large and assumes unsigned bit positions up to 63.

## Test/build signals
Unit tests should cover zero where defined, powers of two, non-powers, 32/64-bit values, and constant-expression use.
