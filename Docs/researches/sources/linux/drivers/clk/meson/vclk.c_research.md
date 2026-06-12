# Research: sources/linux/drivers/clk/meson/vclk.c

## Purpose
This helper implements two Meson video-clock primitives that are slightly richer than generic gate/divider blocks: a gate with a reset pulse and a divider with explicit enable and reset bits. It packages those behaviors as reusable `clk_ops` for display/video clock descriptions elsewhere in the Meson clock tree.

## Important APIs/Data Structures
The implementation operates on `struct clk_regmap` nodes whose `.data` points to either `struct meson_vclk_gate_data` or `struct meson_vclk_div_data` from `vclk.h`. It exports two ops tables, `meson_vclk_gate_ops` and `meson_vclk_div_ops`. The divider path reuses generic divider helpers such as `divider_recalc_rate()`, `divider_determine_rate()`, and `divider_get_val()`.

## Control Flow
Gate enable writes the enable bit and then pulses the associated reset bit high then low, reflecting hardware that expects a reset edge after ungating. Gate disable simply clears enable. Divider set-rate translates a requested rate into a hardware divider value and writes it to the programmed field; enable clears reset and asserts enable, while disable deasserts enable and reasserts reset. `clk_regmap_init` is used as the `.init` hook for both ops tables so the regmap view is ready before other callbacks run.

## Dependencies
The file depends on `vclk.h`, which in turn brings in `clk-regmap.h` and `parm.h`, and on the generic Linux clock framework divider helpers. It exports its symbols in the `CLK_MESON` namespace for use by other Meson clock drivers.

## Integration Points
Display-oriented Meson clock controller files can instantiate `clk_regmap` nodes with `meson_vclk_gate_data` or `meson_vclk_div_data` and point `.ops` at the symbols exported here. That makes this file an implementation utility rather than a standalone OF provider.

## Risks
The reset side effects are hardware-specific and could surprise callers who assume gate enable/disable is idempotent or side-effect free. Because the divider path keeps separate enable, reset, and divider fields, miswired `parm` descriptors can produce rates that look correct in software while hardware remains held in reset. There is also no explicit locking in this file beyond what regmap and the caller provide.

## Test/Build Signals
Build signals are the presence of the exported namespace symbols and successful linkage into Meson clock modules. Runtime checks should confirm that enabling a VCLK branch both ungates and leaves the hardware out of reset, while disabling returns it to reset. For divider users, rate changes should be visible in `clk_summary` and on hardware consumers without requiring manual sequencing in the caller.
