# Research: sources/linux/drivers/clk/bcm/clk-iproc.h

## Purpose
Defines the shared register-description language and exported setup functions for Broadcom iProc clock drivers. This header is the contract between generic PLL logic and SoC-specific clock topology files.

## Important APIs/Data Structures
- Feature flags such as `IPROC_CLK_PLL_HAS_NDIV_FRAC`, `IPROC_CLK_PLL_NEEDS_SW_CFG`, `IPROC_CLK_PLL_SPLIT_STAT_CTRL`, and `IPROC_CLK_PLL_CALC_PARAM`.
- Register descriptor structs: `iproc_clk_reg_op`, `iproc_asiu_gate`, `iproc_pll_aon_pwr_ctrl`, `iproc_pll_reset_ctrl`, `iproc_pll_dig_filter_ctrl`, `iproc_pll_sw_ctrl`, `iproc_pll_vco_ctrl`, `iproc_clk_enable_ctrl`.
- Top-level descriptors: `struct iproc_pll_ctrl`, `struct iproc_clk_ctrl`, and `struct iproc_asiu_div`.
- Exported setup entry points: `iproc_armpll_setup()`, `iproc_pll_clk_setup()`, and `iproc_asiu_setup()`.

## Control Flow
This file does not execute control flow itself. Instead, SoC glue code populates the descriptors here and passes them into common helpers. Those helpers interpret `offset/shift/width` tuples and feature flags to choose register bases, power/reset sequencing, fractional divider support, and leaf clock registration.

## Dependencies
- Depends on kernel types, device tree types, and common clock framework declarations.
- Used by `clk-iproc-pll.c` for implementation and by SoC files like `clk-ns2.c`, `clk-nsp.c`, and `clk-sr.c` for data definition.

## Integration Points
- Central integration contract for all iProc PLL providers in this subset.
- The flag set encodes hardware family differences without proliferating per-SoC logic in consumer files.

## Risks
- `bit_mask(width)` uses `(1 << width)` and assumes widths stay below native-int width; the driver-side validators and descriptor authors must keep fields sane.
- The header cannot enforce consistency between register descriptors and actual hardware map, so bad table data becomes a runtime MMIO bug.
- Flag combinations are semantically dense; misusing one can alter reset polarity or power-control semantics globally for a PLL.

## Test/Build Signals
- Strong build signal: any consumer missing these struct definitions or prototypes will fail compilation.
- No direct tests; confidence comes from successful registration and runtime behavior in the implementation files.
