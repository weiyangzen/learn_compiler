# Research: sources/linux/drivers/clk/renesas/clk-r8a73a4.c

## Purpose
This file provides the standalone CPG clock registration logic for the R-Mobile APE6 (r8a73a4) platform. It computes fixed-factor and divider clocks directly from hardware CPG registers and DT-provided parent clocks.

## Important APIs/Data Structures
- `struct r8a73a4_cpg` holds exported onecell clock data and the divider lock.
- `div4_clks[]` and `div4_div_table[]` describe the named divider outputs and their legal ratios.
- `r8a73a4_cpg_register_clock()` interprets names like `main`, `pll0`, `pll1`, `pll2*`, `z`, and `z2`.

## Control Flow
`r8a73a4_cpg_clocks_init()` counts `clock-output-names`, allocates onecell storage, maps the CPG base, registers each named clock by calling `r8a73a4_cpg_register_clock()`, and publishes an OF clock provider through `CLK_OF_DECLARE`.

## Dependencies
The file depends on OF helpers, `clk_register_fixed_factor()`, `clk_register_divider_table()`, CPG register access via `readl()`, and the generic Renesas clock framework types.

## Integration Points
The DT compatible is `renesas,r8a73a4-cpg-clocks`. Other Renesas helper code, especially MSTP registration, depends on the clocks exposed here by name.

## Risks
Clock selection is string-driven and register-decoding-heavy; an incorrect interpretation of PLL source bits or divider tables would affect the entire SoC. There is minimal error recovery beyond registration failure logs.

## Test/Build Signals
Static signals are successful compilation and provider registration. Runtime signals are accurate rates for `main`, PLL-derived clocks, `z`/`z2`, and div4 outputs used by downstream devices.
