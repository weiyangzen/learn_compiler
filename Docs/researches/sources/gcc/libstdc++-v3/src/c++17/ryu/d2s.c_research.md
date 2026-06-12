# Research: sources/gcc/libstdc++-v3/src/c++17/ryu/d2s.c

## Purpose
Implements the Ryu double-precision shortest-decimal conversion path used by libstdc++ floating-point formatting. The file converts a finite, non-zero `double` into a compact decimal mantissa/exponent pair and provides the final scientific-notation character emission routine.

## Important APIs/Data Structures
- `floating_decimal_64`: carries `mantissa`, decimal `exponent`, and `sign`.
- `decimalLength17(uint64_t)`: fast digit-count helper for up to 17 digits.
- `d2d(...)`: core binary-to-decimal interval reduction and rounding routine.
- `to_chars(floating_decimal_64, char*)`: prints digits, decimal point, and exponent using `DIGIT_TABLE`.
- `d2d_small_int(...)`: fast path for exactly representable small integers.
- `floating_to_fd64(double)`: public conversion entry point in this unit.

## Control Flow
`floating_to_fd64` decodes IEEE-754 sign/mantissa/exponent bits, rejects zero and exceptional values with `__builtin_abort`, then tries `d2d_small_int`. Non-integer cases go through `d2d`, which computes legal bounds, rescales by powers of 5 using `mulShiftAll64`, trims digits while preserving round-trip correctness, and rounds to even when needed. `to_chars` then emits the mantissa in scientific notation, using pairwise digit copies from `DIGIT_TABLE` and appending a signed exponent.

## Dependencies
- Uses compile-time table selection via `RYU_OPTIMIZE_SIZE`.
- Consumes `DOUBLE_POW5_INV_SPLIT` / `DOUBLE_POW5_SPLIT` from `d2s_full_table.h` in the full-table mode.
- Relies on helpers such as `log10Pow2`, `log10Pow5`, `pow5bits`, `mulShiftAll64`, `div10`, `div100`, `div1e8`, and bit-casting helpers supplied by Ryu support headers.
- Uses `DIGIT_TABLE` for fast decimal emission.

## Integration Points
This file is one half of libstdc++'s Ryu-based floating formatting pipeline for `double`. Other libstdc++ formatting code can call `floating_to_fd64` to obtain a normalized decimal representation and can use `to_chars` to materialize characters without locale involvement.

## Risks
- Exceptional values are intentionally not handled here; callers must filter infinities, NaNs, and zero first.
- Correctness depends on exact table contents and bit-count constants.
- Several optimization branches rely on subtle trailing-zero and tie-to-even logic that is easy to break during refactoring.
- Size-optimized mode changes data sources and arithmetic paths, increasing maintenance surface.

## Test/Build Signals
- Debug instrumentation is gated by `RYU_DEBUG`.
- Alternative arithmetic paths are selected by `RYU_ONLY_64_BIT_OPS` and `RYU_OPTIMIZE_SIZE`.
- The file assumes 17 digits are sufficient for `double` round-tripping and encodes that assumption directly in `decimalLength17`.
