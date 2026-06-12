# Research: sources/linux/drivers/clk/renesas/r8a7745-cpg-mssr.c

## Purpose
This file is the R8A7745 (RZ/G1E) SoC descriptor for the generic Renesas CPG/MSSR framework. It defines the core clocks, module clocks, critical modules, and the Gen2 PLL setup specific to this chip.

## Important APIs/Data Structures
- `r8a7745_core_clks[]` includes input clocks, Gen2 PLLs, fixed-factor outputs, and DIV6P1 clocks for SD/MMC paths.
- `r8a7745_mod_clks[]` enumerates the module clocks and their parent core clocks.
- `r8a7745_crit_mod_clks[]` keeps RWDT and INTC-SYS treated as critical.
- `cpg_pll_configs[]` encodes mode-pin-dependent PLL parameters, including a separate PLL0 multiplier column.
- `r8a7745_cpg_mssr_info` is the exported descriptor.

## Control Flow
`r8a7745_cpg_mssr_init()` reads mode pins, selects the right PLL configuration entry, and calls `rcar_gen2_cpg_init(cpg_pll_config, 3, cpg_mode)`, where the extra argument reflects this SoC’s PLL0 handling. The generic framework then registers core and module clocks from the descriptor.

## Dependencies
It depends on `renesas-cpg-mssr`, `rcar-gen2-cpg`, `rcar-rst`, and the `r8a7745-cpg-mssr.h` binding header.

## Integration Points
This file plugs into the generic Renesas CPG/MSSR registration flow through its `cpg_mssr_info` structure and the Gen2 CPG callback.

## Risks
As a descriptor-heavy file, correctness depends on IDs and PLL tables matching silicon. The distinct PLL0 multiplier handling makes this descriptor slightly less interchangeable with other Gen2 files.

## Test/Build Signals
Build signals are successful compile/link with the shared Gen2/MSSR code. Runtime signals are correct mode-pin PLL setup and availability of the declared SD/MMC, media, and peripheral module clocks.
