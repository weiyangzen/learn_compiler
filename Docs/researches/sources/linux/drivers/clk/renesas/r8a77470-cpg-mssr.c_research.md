# Research: sources/linux/drivers/clk/renesas/r8a77470-cpg-mssr.c

## Purpose
This file provides the R8A77470 (RZ/G1C) CPG/MSSR descriptor, covering core clocks, module clocks, critical modules, and the Gen2 PLL configuration logic for this SoC.

## Important APIs/Data Structures
- `r8a77470_core_clks[]` defines the exported core clocks, including one DIV6P1 SD clock.
- `r8a77470_mod_clks[]` is the module-clock inventory used by the MSSR framework.
- `r8a77470_crit_mod_clks[]` identifies critical clocks that must not be disabled.
- `cpg_pll_configs[]` maps mode pins to PLL1/PLL3 multipliers and EXTAL divisors.
- `r8a77470_cpg_mssr_info` is the main descriptor handed to the generic framework.

## Control Flow
`r8a77470_cpg_mssr_init()` reads mode pins, picks a PLL config by `CPG_PLL_CONFIG_INDEX()`, and passes it to `rcar_gen2_cpg_init()`. The generic CPG/MSSR core then registers the declared clocks.

## Dependencies
It depends on `renesas-cpg-mssr`, `rcar-gen2-cpg`, `rcar-rst`, and `r8a77470-cpg-mssr.h`.

## Integration Points
The file serves as SoC-specific input to the generic Renesas CPG/MSSR code. DT consumers ultimately see only the published clocks and module IDs, not the descriptor internals.

## Risks
One PLL table slot is explicitly invalid for a prohibited mode setting. If mode-pin decoding or validation changes incorrectly, the generic init path could receive unusable PLL parameters.

## Test/Build Signals
Build signals are successful linkage with shared Gen2/MSSR helpers. Runtime signals are correct mode-pin decoding, valid provider registration, and expected module-clock availability for this RZ/G1C platform.
