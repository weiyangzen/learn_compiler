# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/spl_fixpt31_32.c

## Purpose

This file implements non-inline arithmetic and conversion routines for SSPL's signed 31.32 fixed-point type. It provides fraction construction, multiplication, square, reciprocal, trigonometric helpers, exponent/logarithm approximations, and hardware-format conversion helpers.

## Important APIs/Data Structures

- Static constants include `spl_fixpt_two_pi`, `spl_fixpt_ln2`, and `spl_fixpt_ln2_div_2`.
- `spl_fixpt_from_fraction()` creates a fixed-point value from integer numerator and denominator with fractional-bit construction and LSB rounding.
- `spl_fixpt_mul()` and `spl_fixpt_sqr()` implement fixed-point multiplication with integer/fractional decomposition.
- `spl_fixpt_recip()`, `spl_fixpt_sinc()`, `spl_fixpt_sin()`, `spl_fixpt_cos()`, `spl_fixpt_exp()`, and `spl_fixpt_log()` provide math functions used by scaler calculations.
- `spl_fixpt_u4d19()`, `u3d19()`, `u2d19()`, `u0d19()`, `spl_fixpt_clamp_u0d14()`, `spl_fixpt_clamp_u0d10()`, and `spl_fixpt_s4d19()` convert fixed-point values into hardware integer/fraction field encodings.
- `spl_fixpt_from_ux_dy()` and `spl_fixpt_from_int_dy()` construct fixed-point values from hardware-style integer/fraction encodings.

## Control Flow

- Fraction construction divides the absolute numerator by the absolute denominator, then iteratively shifts the remainder through all 32 fractional bits and rounds the least significant bit.
- Multiplication separates integer and fractional parts, accumulates integer-integer, integer-fraction, and fraction-fraction products, rounds the fractional product, and reapplies the final sign.
- `sinc()` normalizes arguments outside the `[-2pi, 2pi]` range, evaluates a Taylor-like recurrence, and compensates when normalization changed the argument.
- `sin()` multiplies the input by `sinc(input)`, while `cos()` evaluates a recurrence over the squared argument and assumes the caller provides a suitable range.
- `exp()` reduces the argument by multiples of `ln(2)`, evaluates a Taylor series for the reduced argument, and shifts or divides by powers of two.
- `log()` uses an iterative Newton-style update involving `exp(res)` until the error is below a fixed raw threshold.
- Hardware conversion helpers mask or clamp integer/fraction portions into requested `uX.dY` or `s4.d19` encodings.

## Dependencies

- Includes `spl_fixpt31_32.h`, which brings in assertions, OS division wrappers, constants, inline helpers, and the public prototypes.
- Uses division wrappers such as `spl_div64_u64_rem()` and `spl_div64_s64()` from `spl_os_types.h`.
- Uses `SPL_ASSERT()` heavily for overflow and domain assumptions.
- Uses fixed-point inline helpers from the header, including add, sub, div, shift, abs, round, and comparisons.

## Integration Points

- Scaler filter code uses `spl_fixpt_from_fraction()` and fixed-point constants for ratio bucket comparisons.
- Scaler register programming code can use the `u*d*` and clamp conversion helpers to produce packed hardware ratio/init fields.
- Custom float conversion depends on fixed-point comparison, shifting, subtraction, negation, and floor helpers backed by this implementation.
- `dc_spl_types.h` exposes `struct spl_fixed31_32` throughout the SPL input, scratch, and output structures, making this file foundational for SPL math.

## Risks

- Division by zero is not specially handled in `spl_fixpt_from_fraction()` or `spl_fixpt_recip()`.
- Many overflow/domain checks are assertions. In non-debug builds they may warn but not prevent continued execution.
- `cos()` explicitly notes missing argument normalization and can produce incorrect results outside the expected range.
- `exp()`, `log()`, and `pow()` have documented range limitations and approximation assumptions.
- Hardware conversion helpers truncate fractional bits and may silently mask integer overflow unless using a clamp variant.
- Negative minimum values can be problematic for absolute-value logic because two's-complement minimum magnitude is not representable as positive signed `long long`.

## Test/Build Signals

- Build signal: this file must link with all non-inline fixed-point symbols referenced by filters and custom float code.
- Unit signal: test fraction construction, multiplication, square, reciprocal, and hardware conversions against known raw 31.32 values.
- Boundary signal: test negative values, values near integer field limits, denominator edge cases, and clamp minimum behavior.
- Approximation signal: compare `sin`, `cos`, `exp`, and `log` against tolerance-limited reference values within the documented supported domains.
- Warning signal: debug builds should exercise overflow and invalid-domain assertions.
