# Research: sources/linux/drivers/clk/x86/clk-cgu.c

## Purpose
This file is the generic clock-generation helper layer for the LGM CGU, implementing muxes, dividers, fixed clocks, fixed factors, gates, and dual-divider clocks.

## Important APIs/Data Structures
- Runtime types: `lgm_clk_mux`, `lgm_clk_divider`, `lgm_clk_gate`, and `lgm_clk_ddiv`.
- Registration helpers: `lgm_clk_register_branches()` for mixed branch tables and `lgm_clk_register_ddiv()` for the special dual-divider clocks.
- `lgm_clk_mux_*`, `lgm_clk_divider_*`, and `lgm_clk_gate_*` functions implement common clock framework operations using the regmap helper functions from `clk-cgu.h`.
- `lgm_clk_get_ddiv_val()` searches valid factor pairs for the dual-divider hardware.

## Control Flow
- SoC code passes descriptor arrays from `clk-cgu.h` macros into `lgm_clk_register_branches()` and `lgm_clk_register_ddiv()`.
- The helper switches on `enum lgm_clk_type` and instantiates the matching clock object.
- Divider and dual-divider rate ops compute rounded rates from register fields and write back the nearest supported divisors.
- Some gate clocks can be intentionally omitted by returning `NULL` when the descriptor does not carry `GATE_CLK_HW`, leaving them under external power-management control.

## Dependencies
- Depends on the common clock framework, regmap, and descriptor macros/types from `clk-cgu.h`.

## Integration Points
- `clk-lgm.c` is the direct consumer, supplying all branch and dual-divider descriptors for the LGM SoC.
- Resulting clocks populate a one-cell provider exported from the platform driver.

## Risks
- `lgm_clk_register_fixed()` repurposes `mux_flags` to store the fixed rate, which is compact but non-obvious.
- Returning `NULL` for software-excluded gates means provider slots may intentionally contain no clock, so consumers must understand that policy.
- Rate rounding for dual-divider clocks is constrained by small hardware divider ranges and may reject some targets.

## Test/Build Signals
- Build success requires the common clock framework and regmap.
- Runtime signals are correct registration of mixed branch types and valid rounded rates for divider and ddiv outputs.
