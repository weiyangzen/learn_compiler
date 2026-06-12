# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/bw_fixed.h

## Purpose
`bw_fixed.h` provides a fixed-point arithmetic type used by older DCE bandwidth and watermark calculations. It represents values as signed 64-bit integers with 24 fractional bits and exposes conversion, arithmetic, rounding, and comparison helpers.

## Important APIs/data structures
`struct bw_fixed` wraps `int64_t value`. `BW_FIXED_BITS_PER_FRACTIONAL_PART` fixes the fractional precision at 24 bits. `BW_FIXED_GET_INTEGER_PART`, `BW_FIXED_MIN_I32`, and `BW_FIXED_MAX_I32` describe integer extraction and compile-time conversion bounds.

Inline helpers include `bw_min2`, `bw_max2`, `bw_min3`, `bw_max3`, `bw_int_to_fixed`, `bw_fixed_to_int`, `fixed31_32_to_bw_fixed`, `bw_add`, `bw_sub`, `bw_div`, `bw_mod`, and comparison helpers. Out-of-line functions declared here include `bw_int_to_fixed_nonconst`, `bw_frc_to_fixed`, `bw_mul`, `bw_floor2`, and `bw_ceil2`.

## Control flow
Callers convert integers or fractions into `bw_fixed`, perform arithmetic, round to a significance, then compare against bandwidth thresholds. `bw_int_to_fixed` has a compile-time fast path guarded by `__builtin_constant_p` and `BUILD_BUG_ON`; dynamic values go through `bw_int_to_fixed_nonconst`.

## Dependencies
This header assumes kernel integer types, `bool`, `BUILD_BUG_ON`, and `div64_u64_rem` are available through the including compilation unit. It is included by `dce_calcs.h` and `dcn_calcs.h`.

## Integration points
The type is embedded throughout DCE bandwidth structures in `dce_calcs.h` and appears in conversion utilities such as `custom_float.h`. It forms the numeric basis for DCE-era watermark and clock calculations.

## Risks
Overflow and sign handling are the main risks. Left-shifting converted integers beyond the bounded range is blocked only for compile-time constants; runtime validation depends on the out-of-line implementation. `bw_mod` casts the remainder destination to `uint64_t *`, so signed values require careful implementation assumptions.

## Test/build signals
Build signals are successful compilation of bandwidth calculation users and availability of the out-of-line arithmetic functions. Test signals should cover conversion boundaries, negative fixed31_32 conversion, multiplication/division precision, ceil/floor behavior, and representative DCE bandwidth validation results.
