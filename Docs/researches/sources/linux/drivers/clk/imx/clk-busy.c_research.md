# Research: sources/linux/drivers/clk/imx/clk-busy.c

## Purpose
Wraps standard divider and mux clocks with post-write busy-bit polling, for i.MX hardware that needs confirmation that a rate or parent transition has completed.

## Important APIs/Data Structures
Defines `struct clk_busy_divider` and `struct clk_busy_mux`, each embedding the generic clock type plus the busy register and bit. Exported constructors are `imx_clk_hw_busy_divider()` and `imx_clk_hw_busy_mux()`.

## Control Flow
`clk_busy_wait()` polls a busy bit for up to 10 ms. Divider and mux ops delegate recalc/get-parent logic to the underlying generic ops, but their `set_rate` or `set_parent` methods call the generic setter first and then block in `clk_busy_wait()`.

## Dependencies
Depends on shared `imx_ccm_lock` from `clk.h`, common clock divider/mux ops, MMIO reads, and jiffies-based timeout helpers.

## Integration Points
Used by SoC-specific i.MX clock trees that have asynchronous hardware propagation for parent/rate changes. The constructors return `struct clk_hw *` for integration into larger composite or onecell trees.

## Risks
Busy polling is hardcoded to 10 ms, so unusually slow hardware can time out spuriously. The wrappers assume the generic op succeeded before polling; if hardware ignores the write, callers see only the timeout rather than the underlying cause.

## Test/Build Signals
Exported constructor symbols are the build signal. Runtime validation is observing successful parent/rate transitions without `-ETIMEDOUT` on hardware that sets the busy bit.
