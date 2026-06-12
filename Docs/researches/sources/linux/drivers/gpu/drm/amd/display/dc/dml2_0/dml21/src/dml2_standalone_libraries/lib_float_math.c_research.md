# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_standalone_libraries/lib_float_math.c

## Purpose

This file provides small standalone floating-point math helpers used by DML2.1 code without relying on the standard math library. The file notes that it is hardware-provided, GCC-parseable reference logic and should generally remain as-is.

## Important APIs/Data Structures

- Scalar helpers: `math_mod`, `math_min2`, `math_max2`, `math_fabs`, and `math_round`.
- Rounding helpers: `math_floor2`, `math_floor`, `math_ceil`, and `math_ceil2`.
- Multi-value maximum helpers: `math_max3`, `math_max4`, and `math_max5`.
- Approximate exponential/log helpers: recursive integer-exponent `math_pow`, bit-level `math_log`, `math_log2`, and integer `math_log2_approx`.
- Local `isNaN(number)` detects NaN by self-inequality; local `ASSERT` is a no-op in this standalone file.

## Control Flow

- Min/max/mod helpers special-case NaN inputs by returning the other argument.
- Floor/ceil functions rely on integer casts and a `0.99999` bias for ceil.
- `math_pow` recursively halves the integer portion of the exponent and handles negative integer exponents by reciprocal multiplication.
- `math_log` rewrites the float exponent bits to approximate log base 2, then divides by recursive base conversion for non-2 bases.
- `math_log2_approx` repeatedly shifts an integer right to compute floor log2.

## Dependencies

- Includes only `lib_float_math.h`.
- Does not include kernel math or libc math headers.
- Depends on C float/int representation assumptions in `math_log`.

## Integration Points

- Used by DML2.1 PMO/top calculations for timing conversion, MCache viewport math, p-state metadata, and stutter/vblank reservation decisions.
- The matching header exposes these functions to DML2.1 standalone libraries and hardware-derived calculation code.

## Risks

- These helpers are approximate and often integer-cast based; they are not drop-in replacements for IEEE-correct libm functions.
- `math_log` type-puns a `float` through `int *`, which is sensitive to compiler aliasing and representation assumptions.
- `ASSERT` is empty, so invalid inputs such as zero significance in `math_floor2` are not trapped here.
- `math_pow` only meaningfully handles integer exponents despite accepting `float exp`.

## Test/Build Signals

- Build signal: DML2.1 can compile without linking against libm for these operations.
- Unit tests should focus on expected approximation behavior, NaN passthrough behavior in min/max/mod, and edge cases for zero/negative values.
- Integration signal: PMO and SOC15 top calculations that rely on `math_ceil`, `math_floor`, and `math_max2` produce stable mode-support decisions.
