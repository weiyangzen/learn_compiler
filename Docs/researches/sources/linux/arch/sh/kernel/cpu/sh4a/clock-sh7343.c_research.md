# Research: sources/linux/arch/sh/kernel/cpu/sh4a/clock-sh7343.c

## Purpose
This file defines the SH7343 clock tree for the SH clock framework, including fixed root clocks, DLL/PLL-derived parents, DIV4 and DIV6 clocks, MSTP gates, and lookup bindings for on-chip peripherals.

## Important APIs/data structures
- Root clocks: `r_clk`, `extal_clk`, `dll_clk`, and `pll_clk`.
- `dll_recalc()` and `pll_recalc()`: derive clock rates from `PLLCR`, `DLLFRQ`, and `FRQCR`.
- `main_clks[]`, `div4_clks[]`, `div6_clks[]`, `mstp_clks[]`: the core clock-tree arrays.
- `lookups[]`: `clkdev` mappings that attach logical clock IDs to devices and subsystems.
- `arch_clk_init()`: registers the tree with `clk_register()`, `clkdev_add_table()`, `sh_clk_div4_register()`, `sh_clk_div6_register()`, and `sh_clk_mstp_register()`.

## Control flow
- `arch_clk_init()` first chooses `pll_clk.parent` based on a mode-pin test, selecting either `dll_clk` or `extal_clk`.
- It then registers the main clocks, publishes the `clkdev` lookup table, and registers DIV4, DIV6, and MSTP clock groups in sequence.
- Rate recalculation callbacks are used later by the framework whenever a consumer queries current rates.

## Dependencies
- SH clock framework, raw register accessors, mode-pin helpers, and clkdev support.
- Accurate SH7343 register definitions for FRQCR/DLL/PLL and MSTP blocks.
- Device names in `lookups[]` matching the rest of the platform drivers.

## Integration points
- Supplies the authoritative clock topology for SH7343 peripheral drivers.
- `clkdev` IDs here must align with driver `con_id` or `dev_id` strings.
- Setup and probe code for the same SoC rely on this clock tree being available before driver probe.

## Risks
- Large static lookup and gate tables are prone to indexing or device-name drift.
- Parent selection based on mode pins changes the whole tree shape, so misreading mode pins is severe.
- Partial registration failure in `arch_clk_init()` can leave a truncated clock tree.

## Test/build signals
- Build signal is successful SH7343 clock-backend compilation and linkage.
- Runtime checks include expected parent selection, correct derived frequencies, and successful peripheral clock lookups.
- Missing clocks or broken device probes often point back to a lookup or MSTP gate mismatch here.

