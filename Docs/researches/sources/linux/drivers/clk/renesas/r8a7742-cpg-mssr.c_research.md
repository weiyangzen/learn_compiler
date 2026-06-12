# Research: sources/linux/drivers/clk/renesas/r8a7742-cpg-mssr.c

## Purpose
This file is the SoC descriptor for the R8A7742 (RZ/G1H) CPG/MSSR driver. It declares the core clock graph, a large module-clock inventory, critical modules, and the mode-pin-dependent PLL configuration passed to the generic Gen2 CPG code.

## Important APIs/Data Structures
- `r8a7742_core_clks[]` defines input, PLL, fixed-factor, and DIV6P1-backed core clocks.
- `r8a7742_mod_clks[]` enumerates the module clocks exported by MSSR.
- `r8a7742_crit_mod_clks[]` keeps RWDT and INTC-SYS treated as critical.
- `cpg_pll_configs[]` and `CPG_PLL_CONFIG_INDEX()` map mode pins to PLL multipliers/dividers.
- `r8a7742_cpg_mssr_info` is the descriptor consumed by the generic Renesas CPG/MSSR framework.

## Control Flow
During SoC init, `r8a7742_cpg_mssr_init()` reads mode pins via `rcar_rst_read_mode_pins()`, selects the proper PLL config table entry, and calls `rcar_gen2_cpg_init()`. The generic framework then uses `r8a7742_cpg_mssr_info` to register core and module clocks.

## Dependencies
It depends on `renesas-cpg-mssr`, `rcar-gen2-cpg`, `rcar-rst`, and DT bindings from `r8a7742-cpg-mssr.h`.

## Integration Points
This file provides one SoC-specific `cpg_mssr_info` descriptor used by the generic Renesas clock driver for the matching compatible string.

## Risks
The file is almost entirely declarative, so the main risk is table correctness: bad parent IDs, module IDs, or PLL-mode mappings propagate silently into the generic framework. Critical-clock omissions could also lead to boot instability.

## Test/Build Signals
Build signals are successful compilation with the shared Gen2 and MSSR libraries. Runtime signals are correct mode-pin decoding, provider registration, and availability of the enumerated module clocks.
