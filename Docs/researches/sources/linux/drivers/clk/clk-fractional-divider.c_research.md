# Research: sources/linux/drivers/clk/clk-fractional-divider.c

## Purpose
Provides the generic common-clock-framework implementation for fractional divider clocks expressed as `rate = parent_rate * m / n`.

## Important APIs/data structures
- `clk_fractional_divider_general_approximation()` is the exported rational-approximation helper for fitting `m` and `n` within hardware bit widths.
- `clk_fractional_divider_ops` implements recalc, determine-rate, set-rate, and optional debugfs exposure.
- `clk_hw_register_fractional_divider()` allocates and registers `struct clk_fractional_divider`.

## Control flow
- Recalc reads numerator and denominator fields from hardware, optionally adjusts zero-based encodings, and returns the computed rate.
- Determine-rate either clamps to parent rate when requests are impossible or runs a caller-provided approximation callback or the generic approximation helper, then recomputes the achievable rate.
- The generic approximation helper optionally scales the requested rate when `CLK_FRAC_DIVIDER_POWER_OF_TWO_PS` is set so the denominator range remains representable.
- Set-rate recomputes the best rational approximation for the exact parent rate, translates zero-based encodings if needed, and rewrites both fields under lock.
- Debugfs can expose the live numerator and denominator.

## Dependencies
- CCF core and `struct clk_fractional_divider`.
- Rational approximation support from `linux/rational.h` through `rational_best_approximation()`.
- MMIO helpers and optional debugfs.

## Integration points
- Exported ops and approximation helper are used by SoC-specific drivers with fractional divider hardware.
- Public registration functions allow both direct `clk_hw` and `clk` usage.

## Risks
- Hardware-specific flags such as zero-based fields, big-endian access, and power-of-two prescaler assumptions must match the silicon exactly.
- If numerator or denominator reads back as zero, recalc returns the parent rate, which is pragmatic but can mask invalid hardware programming.
- The generic set-rate path does not use a custom approximation callback, so hardware needing nonstandard programming must override behavior externally.

## Test/build signals
- This file has dedicated KUnit coverage in `clk-fractional-divider_test.c` for the generic approximation helper.
- Optional debugfs hooks provide additional runtime observability.
