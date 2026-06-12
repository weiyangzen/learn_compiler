# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/spl_fixpt31_32.h

## Purpose

This header defines SSPL's signed 31.32 fixed-point type, constants, inline arithmetic helpers, rounding helpers, and public prototypes for non-inline math and hardware-format conversions. It is the main fixed-point math contract for SPL scaler code.

## Important APIs/Data Structures

- `struct spl_fixed31_32` wraps a signed `long long value` using 1 sign bit, 31 integer bits, and 32 fractional bits.
- Constants include `spl_fixpt_zero`, `spl_fixpt_epsilon`, `spl_fixpt_half`, and `spl_fixpt_one`.
- Inline constructors and unary helpers include `spl_fixpt_from_int()`, `spl_fixpt_neg()`, and `spl_fixpt_abs()`.
- Inline comparisons include `spl_fixpt_lt()`, `spl_fixpt_le()`, and `spl_fixpt_eq()`.
- Inline min/max/clamp, shifts, add/subtract, integer multiply/divide wrappers, `spl_fixpt_pow()`, floor/round/ceil, and truncate helpers are provided.
- Non-inline prototypes cover `spl_fixpt_from_fraction()`, `spl_fixpt_mul()`, `spl_fixpt_sqr()`, reciprocal, trig/transcendent functions, hardware encoders, and constructors from hardware field encodings.

## Control Flow

- Most simple operations are inline and operate directly on the raw `value` field.
- Addition, subtraction, and left shift assert against overflow before mutating or returning a result.
- Right shift preserves sign by shifting the absolute magnitude and restoring negativity afterward.
- `spl_fixpt_div()` and `spl_fixpt_div_int()` delegate to `spl_fixpt_from_fraction()` using raw fixed-point values.
- `spl_fixpt_pow()` computes `exp(log(arg1) * arg2)` and special-cases `0^0` as one and `0^n` as zero.
- Rounding helpers convert raw fixed-point values to signed integers by adding half or nearly one unit before shifting.

## Dependencies

- Includes `spl_debug.h` for `SPL_ASSERT()`.
- Includes `spl_os_types.h` for namespace macros and OS type/division helpers.
- Defines fallback `LLONG_MIN` and `LLONG_MAX` when unavailable.
- Non-inline functions are implemented in `spl_fixpt31_32.c`.

## Integration Points

- `dc_spl_types.h` embeds `struct spl_fixed31_32` in scaler ratios, reciprocal ratios, and filter initial phase structures.
- Scaler filter selection compares raw `value` fields against `spl_fixpt_one` and fraction-derived thresholds.
- Custom float conversion uses the inline comparison, shift, floor, negation, and arithmetic helpers.
- Hardware programming paths use the `u4d19`, `u3d19`, `u2d19`, `u0d19`, clamp, and signed conversion APIs to translate scaler math into register fields.

## Risks

- The API assumes callers respect documented domains for logarithm, exponential, trigonometric, and power functions.
- Assertions catch many overflows but do not guarantee hard failure in all build configurations.
- `spl_fixpt_floor()` for negative values truncates toward zero rather than mathematical floor for non-integer negative values, despite the comment.
- `spl_fixpt_div_int()` casts the divisor to `int` through `spl_fixpt_from_int((int)arg2)`, so large `long long` divisors would be truncated.
- Direct access to `.value` is common and useful, but it can bypass helper-level assertions and range checks.

## Test/Build Signals

- Build signal: translation units including this header need Linux type definitions and namespace macros from `spl_os_types.h`.
- API signal: any change to `struct spl_fixed31_32` or constants affects every SSPL ratio and math consumer.
- Unit signal: inline helpers should be tested for positive, negative, zero, overflow-boundary, and fractional values.
- Compatibility signal: hardware conversion outputs should be checked against register-format expectations for each `uX.dY` helper.
