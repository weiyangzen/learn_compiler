# Research: sources/linux/drivers/clk/clk-fixed-rate.c

## Purpose
Provides the generic common-clock-framework implementation for clocks with immutable frequency and optional fixed accuracy.

## Important APIs/data structures
- `clk_fixed_rate_ops` supplies `recalc_rate` and `recalc_accuracy`.
- `__clk_hw_register_fixed_rate()` is the shared constructor behind all public registration helpers.
- OF support is implemented through `_of_fixed_clk_setup()`, `of_fixed_clk_setup()`, and a builtin platform-driver fallback.

## Control flow
- Recalc callbacks simply return the stored fixed rate or either the stored accuracy or parent accuracy depending on `CLK_FIXED_RATE_PARENT_ACCURACY`.
- Registration allocates a `struct clk_fixed_rate`, fills init metadata, registers it against a device or OF node, and optionally attaches devres cleanup.
- OF setup reads `clock-frequency`, optional `clock-accuracy`, and `clock-output-names`, then registers a simple provider.
- If early OF setup already succeeded, the fallback platform-driver probe becomes a no-op path.

## Dependencies
- Core CCF registration.
- OF and platform-driver support.
- Heap allocation or devres allocation depending on caller.

## Integration points
- Exported helpers are used directly by many platform clock drivers.
- Matches `compatible = "fixed-clock"` through `CLK_OF_DECLARE` and builtin platform driver.

## Risks
- The model is intentionally immutable; any caller that expects dynamic parent influence beyond accuracy propagation is using the wrong primitive.
- OF setup returns `-EIO` if `clock-frequency` is missing, so DT correctness is mandatory.
- Parent accuracy propagation is opt-in through fixed-rate flags and easy to overlook.

## Test/build signals
- This file has dedicated KUnit coverage in `clk-fixed-rate_test.c`.
- Build/runtime signals include exported ops, OF declaration, and builtin platform-driver registration.
