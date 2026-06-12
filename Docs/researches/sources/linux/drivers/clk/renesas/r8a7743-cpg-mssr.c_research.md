# Research: sources/linux/drivers/clk/renesas/r8a7743-cpg-mssr.c

## Purpose
This file defines the R8A7743 (RZ/G1M) CPG/MSSR clock descriptor, including core clocks, module clocks, critical modules, and Gen2 PLL configuration logic. It also contains a compatibility-specific adjustment for the closely related R8A7744 variant.

## Important APIs/Data Structures
- `r8a7743_core_clks[]` and `r8a7743_mod_clks[]` are the main declarative clock inventories.
- `r8a7743_crit_mod_clks[]` marks critical modules such as RWDT and INTC-SYS.
- `cpg_pll_configs[]` maps mode pins to Gen2 PLL parameters.
- `r8a7743_cpg_mssr_info` is the exported SoC descriptor.

## Control Flow
`r8a7743_cpg_mssr_init()` reads mode pins, selects the Gen2 PLL config, and then checks whether the DT node is compatible with `renesas,r8a7744-cpg-mssr`. For that variant it patches the `ZG` core-clock divisor before calling `rcar_gen2_cpg_init()`.

## Dependencies
It depends on `renesas-cpg-mssr`, `rcar-gen2-cpg`, `rcar-rst`, OF compatibility helpers, and `r8a7743-cpg-mssr.h`.

## Integration Points
The descriptor feeds the generic Renesas CPG/MSSR framework, and the compatibility check allows one source file to serve both R8A7743 and R8A7744 layouts with a small divisor tweak.

## Risks
The file mutates a global core-clock table for the R8A7744 path, so variant handling is stateful rather than purely declarative. A wrong compatible string would silently choose the wrong `ZG` divisor.

## Test/Build Signals
Build signals are successful compilation with Gen2 CPG/MSSR libraries. Runtime signals are correct PLL config selection and correct `ZG` rate on both R8A7743 and R8A7744-compatible systems.
