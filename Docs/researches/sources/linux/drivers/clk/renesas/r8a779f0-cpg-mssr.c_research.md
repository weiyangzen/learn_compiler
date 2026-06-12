# Research: sources/linux/drivers/clk/renesas/r8a779f0-cpg-mssr.c

## Purpose
- Defines the Gen4 `r8a779f0` CPG/MSSR clock topology for the Renesas common clock driver.
- Models a partitioned clock tree with separate MM/RT/PER/HSC derivations, asynchronous peripheral clocks, and a large hardware module namespace.

## Important APIs/Data Structures
- `r8a779f0_core_clks[]` uses Gen4 helper families such as `DEF_GEN4_PLL_F9_24` and `DEF_GEN4_PLL_V9_24` to define PLL1/PLL2/PLL3/PLL6 alongside PLL5, SDSRC, RPCSRC, OCO, and many fixed derivative buses.
- The core clock array explicitly partitions derivatives into MM, RT, PER, HSC, CC, SASYNCPER, and SASYNCRT domains.
- `r8a779f0_mod_clks[]` maps HSCIF, I2C, MSIOF, PCIe, SCIF, SDHI, DMA, timer, watchdog, RSWITCH, Ether SerDes, and UFS modules.
- `r8a779f0_crit_mod_clks[]` contains the watchdog module.
- `cpg_pll_configs[]` and `r8a779f0_cpg_mssr_info` define the SoC's Gen4 PLL plan and exported metadata.

## Control Flow
- `r8a779f0_cpg_mssr_init()` reads mode pins, indexes a 4-entry Gen4 PLL table with bits 14 and 13, and rejects prohibited rows where `extal_div == 0`.
- On success it calls `rcar_gen4_cpg_init()`, after which generic Gen4 registration instantiates clocks according to `r8a779f0_cpg_mssr_info`.
- The `reg_layout` field explicitly declares Gen4 register layout handling to the shared code.

## Dependencies
- Depends on `rcar-gen4-cpg.h`, `renesas-cpg-mssr.h`, Linux clock-provider headers, and `rcar-rst.h`.
- Exports DT clock IDs from `dt-bindings/clock/r8a779f0-cpg-mssr.h`.

## Integration Points
- The file is tightly integrated with shared Gen4 helper semantics for multiple PLL families and the asynchronous peripheral clock scheme.
- Peripheral drivers for PCIe, Ethernet switch, UFS, timers, SDHI, and serial devices all depend on the clock partitions encoded here.
- The MDSEL-defined `R` clock ties runtime timer/watchdog behavior to board strapping and OCO fallback.

## Risks
- The many derived bus families make parent/rate errors harder to spot than in flatter clock trees.
- Prohibited PLL handling is local and explicit; if the table becomes stale relative to hardware revisions, probe failures or bad frequencies are likely.
- The enlarged `num_hw_mod_clks = 28 * 32` space increases the chance of module-ID mistakes.

## Test/Build Signals
- Build signal is successful compilation with Gen4 clock macros and the binding header.
- Runtime validation should target distinct domains: PER timers/I2C, HSC serial and SerDes, PCIe/UFS, and the watchdog path.
- No self-tests are present; boot-time registration plus peripheral initialization is the effective validation route.
