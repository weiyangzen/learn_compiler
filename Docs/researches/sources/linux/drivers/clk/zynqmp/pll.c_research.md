# Research: sources/linux/drivers/clk/zynqmp/pll.c

## Purpose
ZynqMP PLL clock-node driver that manages PLL mode, rate calculation, fractional settings, and firmware-mediated enable or disable behavior.

## Important APIs/Data Structures
- functions: zynqmp_pll_get_mode, zynqmp_pll_set_mode, zynqmp_pll_determine_rate, zynqmp_pll_recalc_rate, zynqmp_pll_set_rate, zynqmp_pll_is_enabled, zynqmp_pll_enable, zynqmp_pll_disable
- data structures: zynqmp_pll, clk_hw, clk_rate_request, clk_init_data
- enums: pll_mode
- macros/constants: to_zynqmp_pll, PLL_FBDIV_MIN, PLL_FBDIV_MAX, PS_PLL_VCO_MIN, PS_PLL_VCO_MAX, FRAC_OFFSET, PLLFCFG_FRAC_EN, FRAC_DIV
- clock framework surface: `struct clk_ops` callbacks implement enable/disable, rate recalculation, parent switching, or rate programming for Common Clock Framework registration.

## Control Flow
The implementation then revolves around zynqmp_pll_get_mode, zynqmp_pll_set_mode, zynqmp_pll_determine_rate, zynqmp_pll_recalc_rate, zynqmp_pll_set_rate, zynqmp_pll_is_enabled.

## Dependencies
- include dependencies: <linux/clk.h>, <linux/clk-provider.h>, <linux/slab.h>, "clk-zynqmp.h"
- depends on the Common Clock Framework for `clk_hw`, `clk_ops`, and clock registration or parent/rate negotiation helpers

## Integration Points

## Risks
- Clock code is register- and topology-sensitive; wrong parent IDs, divider math, or enable sequencing can stall downstream IP blocks or destabilize the whole SoC clock tree.

## Test/Build Signals
- Clock-driver validation comes from successful consumer clock lookups, sensible parent/rate reporting in debugfs, and no warnings during rate changes or late unused-clock handling.
