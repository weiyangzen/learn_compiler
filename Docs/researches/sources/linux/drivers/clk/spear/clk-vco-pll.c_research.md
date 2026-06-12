# Research: sources/linux/drivers/clk/spear/clk-vco-pll.c

## Purpose
This file implements the tightly coupled SPEAr VCO and PLL clock pair, where VCO programming controls mode, `m`, and `n`, and PLL programming selects the output divider `p`. It also provides a combined registration helper that builds both clocks and an optional gate in one step.

## Important APIs/Data Structures
`clk_register_vco_pll()` is the main constructor, while `clk_vco_ops` and `clk_pll_ops` implement the two clock roles. Runtime data is split across `struct clk_vco`, `struct clk_pll`, and the shared `struct pll_rate_tbl`, with register-field macros describing PLL control, feedback, and divider bits.

## Control Flow
The core arithmetic lives in `pll_calc_rate()`, which computes both VCO and PLL outputs from a single rate-table entry. `clk_vco_*` operations select and program mode, `m`, and `n`, while `clk_pll_*` operations report and program only the `p` divider, relying on `CLK_SET_RATE_PARENT` so PLL rate changes can propagate to the VCO path when needed; registration first creates the optional gate, then the VCO clock, then the PLL clock.

## Dependencies
This file depends on Linux clock-provider support, raw I/O, allocation helpers, and the shared SPEAr declarations in `clk.h`. It also reuses `clk_round_rate_index()` from `clk.c`.

## Integration Points
Both `spear1310_clock.c` and `spear1340_clock.c` use `clk_register_vco_pll()` for their main PLL roots. Those roots then feed fixed factors, synthesizers, CPU/AHB/APB derivations, and peripheral muxes across the two SoCs.

## Risks
The VCO and PLL halves are intentionally coupled, so bugs in one side affect the whole root-clock stack. A notable risk in this implementation is that `clk_pll_set_rate()` calls `clk_pll_round_rate_index()` with a `NULL` parent-rate pointer even though that helper reports `prate` as mandatory, which makes the setter rely on error-prone fallback behavior instead of a clean successful path.

## Test/Build Signals
Successful registration of both the VCO and PLL clocks is the first signal, followed by stable root-clock rates and working downstream clocks during boot. Negative signals include `Failed to register vco pll clock`, warning messages about zero denominators, or incorrect CPU/peripheral rates due to bad VCO/PLL coordination.
