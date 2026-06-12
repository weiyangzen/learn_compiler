# Research: sources/linux/drivers/clk/ti/fixed-factor.c

## Purpose
This file provides the DT setup path for TI fixed-factor clocks. It is a thin adapter from TI-specific DT properties to the generic CCF fixed-factor clock registration API.

## Important APIs/data structures
- `of_ti_fixed_factor_clk_setup()`: `CLK_OF_DECLARE` entry for `"ti,fixed-factor-clock"`.
- Consumes DT properties `ti,clock-div`, `ti,clock-mult`, and optional `ti,set-rate-parent`.
- Uses `clk_register_fixed_factor()` and `of_clk_add_provider()`.

## Control flow
The setup function reads the divisor and multiplier from DT, optionally enables `CLK_SET_RATE_PARENT`, resolves the single parent name, registers a fixed-factor clock, publishes it as an OF provider, runs optional autoidle setup, and adds a `clkdev` alias using the DT-derived name.

## Dependencies
- Generic common clock framework fixed-factor support.
- Shared TI helpers `ti_dt_clk_name()`, `of_ti_clk_autoidle_setup()`, and `ti_clk_add_alias()`.

## Integration points
- This file is used by DT nodes that want TI naming and alias behavior on top of a standard fixed-factor clock.
- Alias generation lets other TI code refer to the fixed-factor clock by its node-derived name.

## Risks
- Missing `ti,clock-div` or `ti,clock-mult` causes immediate setup failure with only a log message.
- The function assumes a valid parent at index 0; a missing parent yields a clock with a `NULL` parent name passed into generic registration.

## Test/build signals
- Build signal: registration path is exposed via `CLK_OF_DECLARE`.
- Runtime signal: successful setup produces an OF provider and alias without extra runtime code.
