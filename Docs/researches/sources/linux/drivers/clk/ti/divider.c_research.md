# Research: sources/linux/drivers/clk/ti/divider.c

## Purpose
This file implements TI divider clocks, including rate recalculation, rate selection, rate programming, context save/restore, DT parsing for divider characteristics, and composite-divider component registration.

## Important APIs/data structures
- `struct clk_omap_divider`: runtime divider object defined in `clock.h`.
- Helper functions for encoding/decoding divisors: `_get_div()`, `_get_val()`, `_setup_mask()`, `_is_valid_div()`.
- Rate ops: `ti_clk_divider_recalc_rate()`, `ti_clk_divider_bestdiv()`, `ti_clk_divider_determine_rate()`, `ti_clk_divider_set_rate()`.
- Context ops: `clk_divider_save_context()`, `clk_divider_restore_context()`.
- DT/config parsers: `ti_clk_parse_divider_data()`, `ti_clk_get_div_table()`, `_populate_divider_min_max()`, `ti_clk_divider_populate()`.
- Registration paths: `_register_divider()`, `of_ti_divider_clk_setup()`, `of_ti_composite_divider_clk_setup()`.

## Control flow
For a normal DT divider clock, `of_ti_divider_clk_setup()` allocates a divider object, populates register info and divider constraints from DT, registers the clock, adds an OF provider, and enables optional autoidle setup.

At runtime, recalculation reads the register field and converts it to a divisor according to one-based, power-of-two, or explicit-table semantics. Determine-rate finds the best divisor and optionally rounds the parent rate if `CLK_SET_RATE_PARENT` is set. Set-rate encodes the chosen divisor into the register and pulses an optional latch bit.

Composite divider setup follows the same parsing path but stops after `ti_clk_add_component()` instead of registering a standalone clock.

## Dependencies
- Shared TI register access and latch logic from `clk.c`.
- `clock.h` type definitions and flag constants.
- Common clock framework helper `clk_hw_round_rate()`.
- Optional autoidle setup through `of_ti_clk_autoidle_setup()`.

## Integration points
- `clkctrl.c` can synthesize divider objects using `ti_clk_parse_divider_data()`.
- `composite.c` consumes divider components registered from this file.
- SoC DT nodes with compatible `"ti,divider-clock"` or `"ti,composite-divider-clock"` land here.

## Risks
- Divider semantics are polymorphic; mixing `ONE_BASED`, `POWER_OF_TWO`, and table-driven behavior incorrectly gives silent rate errors.
- `set_rate()` trusts the requested rate and current parent rate rather than recomputing from cached determine-rate state.
- Invalid DT divider tables are only partially validated; sparse or mismatched tables can still produce odd rounding behavior.

## Test/build signals
- Build signal: this file exports `ti_clk_divider_ops` and `ti_clk_parse_divider_data()` for other TI code.
- Runtime signal: bad tables produce explicit parse errors or registration failures.
- Runtime signal: suspend/resume correctness depends on the save/restore hooks preserving the raw divider field.
