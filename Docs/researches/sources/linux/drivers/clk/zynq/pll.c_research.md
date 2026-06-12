# Research: sources/linux/drivers/clk/zynq/pll.c

## Purpose
Common Clock Framework driver for classic Zynq PLL blocks. It converts PLL control/status registers into CCF rate, enable, and disable callbacks used by the SoC clock tree.

## Important APIs/Data Structures
- functions: zynq_pll_determine_rate, zynq_pll_recalc_rate, zynq_pll_is_enabled, zynq_pll_enable, zynq_pll_disable
- data structures: zynq_pll, clk_hw, clk_rate_request, clk, clk_init_data
- macros/constants: to_zynq_pll, PLLCTRL_FBDIV_MASK, PLLCTRL_FBDIV_SHIFT, PLLCTRL_BPQUAL_MASK, PLLCTRL_PWRDWN_MASK, PLLCTRL_PWRDWN_SHIFT, PLLCTRL_RESET_MASK, PLLCTRL_RESET_SHIFT, PLL_FBDIV_MIN, PLL_FBDIV_MAX
- clock framework surface: `struct clk_ops` callbacks implement enable/disable, rate recalculation, parent switching, or rate programming for Common Clock Framework registration.

## Control Flow
The implementation then revolves around zynq_pll_determine_rate, zynq_pll_recalc_rate, zynq_pll_is_enabled, zynq_pll_enable, zynq_pll_disable. Most state transitions are explicit MMIO or firmware transactions, so enable, disable, and reprogram paths are register-driven rather than abstracted through high-level helpers.

## Dependencies
- include dependencies: <linux/clk/zynq.h>, <linux/clk-provider.h>, <linux/slab.h>, <linux/io.h>
- depends on the Common Clock Framework for `clk_hw`, `clk_ops`, and clock registration or parent/rate negotiation helpers

## Integration Points

## Risks
- Clock code is register- and topology-sensitive; wrong parent IDs, divider math, or enable sequencing can stall downstream IP blocks or destabilize the whole SoC clock tree.
- Busy-wait loops rely on hardware lock or status bits; if firmware or silicon never signals completion, the CPU can spin indefinitely during early boot or clock enable.
- Register ordering matters. Small changes to read/modify/write sequences can leave counters, compare registers, or clock gates in partially programmed states.

## Test/Build Signals
- Clock-driver validation comes from successful consumer clock lookups, sensible parent/rate reporting in debugfs, and no warnings during rate changes or late unused-clock handling.
