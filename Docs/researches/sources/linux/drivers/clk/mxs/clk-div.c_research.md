# Research: sources/linux/drivers/clk/mxs/clk-div.c

## Purpose
Wraps the generic CCF divider clock with MXS-specific busy-bit handling so divider changes are not considered complete until hardware reports the update has settled.

## Important APIs/Data Structures
- `struct clk_div` embeds `struct clk_divider` plus the original `clk_ops`, the target register, and the busy-bit shift.
- `clk_div_recalc_rate()` and `clk_div_determine_rate()` delegate to `clk_divider_ops`.
- `clk_div_set_rate()` first calls the generic divider implementation and then waits through `mxs_clk_wait()`.
- `mxs_clk_div()` allocates the wrapper, fills `clk_init_data`, and registers the clock with `CLK_DIVIDER_ONE_BASED`.

## Control Flow
Consumers reach this file through `mxs_clk_div()`. After registration, rate recalculation and rate selection are handled by the embedded generic divider implementation, but every successful `set_rate` is followed by a poll of the busy bit before returning to callers.

## Dependencies
Depends on the common clock framework divider helpers, `mxs_lock` from `clk.c`, and `mxs_clk_wait()` from `clk.h`/`clk.c`.

## Integration Points
Used heavily by `clk-imx23.c` and `clk-imx28.c` to represent CPU, bus, EMI, SSP, and LCD divisors that sit between muxes and gate clocks.

## Risks
The wrapper assumes the hardware uses one-based divisors and a dedicated busy bit; applying it to registers with different semantics would silently skew rates or hang on the wait loop. Allocation failure or registration failure returns an error clock, so callers must propagate errors correctly.

## Test/Build Signals
Build coverage is any MXS clock configuration. Runtime signals are successful rate changes on clocks backed by busy bits and absence of `-ETIMEDOUT` from `mxs_clk_wait()` under clock reconfiguration workloads.
