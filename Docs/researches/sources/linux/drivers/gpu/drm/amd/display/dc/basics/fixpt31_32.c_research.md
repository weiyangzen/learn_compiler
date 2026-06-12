# Research: sources/linux/drivers/gpu/drm/amd/display/dc/basics/fixpt31_32.c

## Purpose

`fixpt31_32.c` implements arithmetic and conversion helpers for AMD Display Core's `struct fixed31_32` fixed-point numeric type. The type represents signed fixed-point values with a 31-bit integer-side capacity and 32 fractional bits, allowing display code to perform deterministic math in kernel space without floating-point operations.

## Important APIs and Data Structures

- `struct fixed31_32` is the central value type, included from `include/fixed31_32.h`; this file manipulates its raw `long long value` field.
- Constants `dc_fixpt_two_pi`, `dc_fixpt_ln2`, and `dc_fixpt_ln2_div_2` provide fixed-point constants for trigonometric and exponential functions.
- `dc_fixpt_from_fraction()` converts signed numerator/denominator pairs into fixed-point values using integer division, bitwise fractional construction, and final rounding.
- `dc_fixpt_mul()` and `dc_fixpt_sqr()` implement multiplication and squaring by splitting integer and fractional parts to avoid direct fixed-point overflow where possible.
- `dc_fixpt_recip()`, `dc_fixpt_sinc()`, `dc_fixpt_sin()`, `dc_fixpt_cos()`, `dc_fixpt_exp()`, and `dc_fixpt_log()` provide higher-level math operations.
- `dc_fixpt_u4d19()`, `dc_fixpt_u3d19()`, `dc_fixpt_u2d19()`, `dc_fixpt_u0d19()`, `dc_fixpt_clamp_u0d14()`, `dc_fixpt_clamp_u0d10()`, and `dc_fixpt_s4d19()` convert fixed-point values into hardware-style packed integer/fraction formats.
- `dc_fixpt_from_ux_dy()` and `dc_fixpt_from_int_dy()` convert packed integer/fraction formats back into `fixed31_32`.

## Control Flow

The file starts with small internal helpers: `abs_i64()` normalizes signed values, `complete_integer_division_u64()` wraps `div64_u64_rem()`, and macros isolate integer and fractional portions of raw fixed-point values.

`dc_fixpt_from_fraction()` determines the sign, divides the absolute numerator by denominator, then iteratively shifts the remainder to build the 32-bit fractional part. It rounds up the least significant bit based on the remaining fraction and reapplies the sign.

Multiplication and squaring split operands into integer and fractional pieces, accumulate integer-integer, integer-fraction, and fraction-fraction terms, round the fractional product, and assert that intermediate additions fit in `LLONG_MAX`.

Trigonometric functions use Taylor-style recurrences. `dc_fixpt_sinc()` normalizes arguments larger than `2*pi` and computes a reciprocal-series form; `dc_fixpt_sin()` multiplies `arg` by `sinc(arg)`; `dc_fixpt_cos()` uses a similar recurrence but explicitly notes missing argument normalization.

`dc_fixpt_exp()` reduces large arguments with `ln(2)`, computes the residual through a Taylor helper for `abs(r) < 1`, and scales by powers of two. `dc_fixpt_log()` applies an iterative Newton-like update using `exp()` until the raw fixed-point error is small.

Conversion helpers use `ux_dy()` to truncate and pack requested integer and fractional bit widths, with clamp variants enforcing a minimum and saturating on overflow.

## Dependencies

The file includes `dm_services.h` and `include/fixed31_32.h`. It relies on kernel 64-bit division helpers (`div64_u64_rem`, `div64_s64`), assertion macros, fixed-point inline helpers/constants declared in the header (`dc_fixpt_one`, `dc_fixpt_zero`, `dc_fixpt_half`, comparison helpers, add/sub/div/shift helpers), and standard fixed-width integer limits.

## Integration Points

These helpers are general-purpose math primitives for display calculations and hardware register programming paths. The packed-format conversion functions are specifically oriented toward scaler or other display hardware fields that expect Ux.y or Sx.y fixed-point encodings. Other Display Core code can call the exported `dc_fixpt_*` functions while keeping the actual arithmetic deterministic and kernel-safe.

## Risks

- Division by zero is not guarded in `dc_fixpt_from_fraction()` or reciprocal paths; callers must validate denominators.
- Several functions rely on `ASSERT()` for overflow and domain checks. In non-debug builds, invalid inputs may still produce wrapped or undefined-looking values.
- `dc_fixpt_cos()` has a TODO for argument normalization, so large cosine arguments are less robust than the normalized `sinc()` path.
- `dc_fixpt_log()` lacks explicit NaN/negative/zero handling beyond `ASSERT(arg.value > 0)` and uses a fixed raw error threshold.
- Packing helpers truncate rather than round fractional bits, and clamp helpers return a minimum of one for very small values.
- `dc_fixpt_from_ux_dy()` reconstructs values with bit operations that depend on caller-provided bit widths being sensible.

## Test and Build Signals

Build validation should ensure this file compiles anywhere `include/fixed31_32.h` is used in AMD Display Core. Useful tests include fixed numerator/denominator conversion vectors, multiply/square overflow-boundary cases, reciprocal and division-by-zero caller validation, trigonometric comparisons over small and large arguments, exponential/log inverse checks over positive domains, and hardware-format conversion vectors for U4.19, U3.19, U2.19, U0.19, U0.14, U0.10, and S4.19 encodings.
