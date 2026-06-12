# Research: sources/linux/drivers/clk/renesas/r8a7792-cpg-mssr.c

## Purpose
- Encodes the Gen2 clock/reset description for the compact `r8a7792` SoC.
- Supplies the SoC-specific core clocks, reduced module gate table, critical-module list, and PLL-mode selection rules to the common Renesas CPG/MSSR code.

## Important APIs/Data Structures
- `r8a7792_core_clks[]` defines a smaller Gen2 tree with only `extal` as external input, a `qspi` base clock, and many fixed outputs derived from PLL0/PLL1/PLL3.
- `r8a7792_mod_clks[]` is a compact module inventory for timers, serial blocks, SDHI, DU, DMA, CAN, and media.
- `cpg_pll_configs[]` uses `struct rcar_gen2_cpg_pll_config` entries that include an extra PLL0 multiplier field compared with simpler Gen2 variants.
- `r8a7792_crit_mod_clks[]` tracks the critical watchdog/GIC-related module clocks.
- `r8a7792_cpg_mssr_info` publishes the final metadata.

## Control Flow
- `r8a7792_cpg_mssr_init()` reads mode pins, reduces bits 14/13/19 into a three-bit index, and selects one of eight PLL profiles.
- The chosen configuration is passed to `rcar_gen2_cpg_init()` with divisor parameter `3`, matching this SoC's PLL0 interpretation.
- The shared Gen2 registration code then materializes clocks and module gates from the exported metadata arrays.

## Dependencies
- Uses `renesas-cpg-mssr.h` and `rcar-gen2-cpg.h` for all common abstractions.
- Uses `rcar-rst.h` to read the boot strap pins.
- Exposes DT clock IDs from `dt-bindings/clock/r8a7792-cpg-mssr.h`.

## Integration Points
- Hooks into the standard Renesas clock-provider path through `r8a7792_cpg_mssr_info`.
- Because the module set is smaller, downstream device coverage is concentrated around timers, serial, display, CAN, and storage drivers.
- The fixed-core clock definitions here are the implementation behind the DT clock IDs that platform DTS files reference.

## Risks
- The extra PLL0 multiplier semantics make this file slightly less interchangeable with neighboring Gen2 drivers.
- The compact module map reduces surface area, but omissions are still high impact because many peripherals have only one possible clock source.
- Fixed clocks such as `rcan`, `cp`, and `osc` depend on exact divisor constants that are easy to mistype and hard to notice without rate checks.

## Test/Build Signals
- Build validation is a clean compile against the Gen2 helper API and binding header.
- Runtime validation is successful registration of the clock provider and correct rates for QSPI, SDHI, timers, and CAN-related consumers.
- No unit tests are present; practical coverage comes from booting `r8a7792` hardware and observing peripheral probe success.
