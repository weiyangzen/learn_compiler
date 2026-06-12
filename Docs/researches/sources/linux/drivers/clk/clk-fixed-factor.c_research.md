# Research: sources/linux/drivers/clk/clk-fixed-factor.c

## Purpose
Provides the generic common-clock-framework implementation for fixed-factor clocks whose output is always `parent * mult / div`.

## Important APIs/data structures
- `clk_fixed_factor_ops` implements `determine_rate`, `set_rate`, `recalc_rate`, and `recalc_accuracy`.
- `__clk_hw_register_fixed_factor()` is the central constructor shared by all public and devm registration wrappers.
- OF support is implemented by `_of_fixed_factor_clk_setup()` and the corresponding platform-driver fallback.

## Control flow
- Rate recalculation multiplies by `mult` and divides by `div` using 64-bit arithmetic.
- `determine_rate()` optionally asks the parent to move if `CLK_SET_RATE_PARENT` is set, then recomputes the child rate from the parent result.
- `set_rate()` is a deliberate no-op because the requested rate should already have been constrained to the fixed-factor relationship by `determine_rate()`.
- Registration helpers select parent source style from name, `clk_hw`, or `clk_parent_data`, allocate either devres-backed or heap-backed storage, register the clock, and attach cleanup where needed.
- OF setup reads `clock-div`, `clock-mult`, and optional `clock-output-names`, registers the clock, and adds a simple provider.

## Dependencies
- Core CCF registration and OF provider support.
- `struct clk_fixed_factor` from the generic clock headers.

## Integration points
- Exported registration helpers are widely reused by SoC clock drivers and by this directory’s test and provider code.
- Supports firmware-name based parenting for DT consumers and early OF declaration for `"fixed-factor-clock"`.

## Risks
- The model is intentionally static; callers expecting runtime mutability must not use it.
- OF fallback behavior clears `OF_POPULATED` on registration failure so probe can retry later, which is useful but easy to miss when debugging duplicate registration attempts.
- Accuracy semantics depend on `CLK_FIXED_FACTOR_FIXED_ACCURACY`; otherwise parent accuracy is propagated.

## Test/build signals
- No tests live in this file, but behavior is exercised indirectly by many users and by related fixed-rate/fixed-factor infrastructure.
- Build/runtime signals include many exported helpers, OF declaration, and builtin platform-driver fallback.
