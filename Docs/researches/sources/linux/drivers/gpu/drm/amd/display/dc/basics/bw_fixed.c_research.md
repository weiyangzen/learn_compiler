# Research: sources/linux/drivers/gpu/drm/amd/display/dc/basics/bw_fixed.c

## Purpose
This file implements fixed-point arithmetic helpers for DC bandwidth calculations using the `struct bw_fixed` representation.

## Important APIs/Data Structures
Public functions are `bw_int_to_fixed_nonconst`, `bw_frc_to_fixed`, `bw_floor2`, `bw_ceil2`, and `bw_mul`. Local helpers/macros include `abs_i64`, `MAX_I64`, `MIN_I64`, `FRACTIONAL_PART_MASK`, and `GET_FRACTIONAL_PART`. The key data structure is `struct bw_fixed` from `bw_fixed.h`, whose `value` stores integer and fractional bits.

## Control Flow
Integer conversion shifts by the fixed fractional-bit count after range assertions. Fraction conversion divides absolute numerator by denominator, then builds fractional bits by repeated remainder doubling and rounds the least significant bit. Floor and ceil divide by absolute significance and multiply back, adjusting ceil away from zero when needed. Multiplication decomposes both operands into integer and fractional parts, accumulates integer/fractional products with overflow assertions, rounds the fractional product, and reapplies sign.

## Dependencies
The file depends on `dm_services.h` for `ASSERT`, `bw_fixed.h` for representation constants/macros, and kernel 64-bit division helpers such as `div64_u64_rem` and `div64_s64`.

## Integration Points
It is included in the DC basics build and provides fixed-point math to display bandwidth and DCE/DC calculation code.

## Risks
The arithmetic relies on assertions for overflow and valid ranges; disabled assertions may leave fewer runtime protections. `abs_i64(MIN_I64)` is not representable as positive signed before conversion and should be avoided by callers. Rounding behavior is embedded in conversion and multiplication, so changing it can perturb bandwidth thresholds.

## Test/Build Signals
Unit-style validation should cover positive/negative fractions, denominator rejection, floor/ceil with negative values, multiplication near range limits, and rounding boundaries. Build signals come from inclusion through `dc/basics/Makefile`.
