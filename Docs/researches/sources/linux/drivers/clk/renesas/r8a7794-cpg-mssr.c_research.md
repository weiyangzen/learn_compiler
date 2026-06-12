# Research: sources/linux/drivers/clk/renesas/r8a7794-cpg-mssr.c

## Purpose
- Describes the `r8a7794` Gen2 CPG/MSSR layout for the common Renesas clock infrastructure.
- Provides a narrower clock tree and module set than the larger Gen2 SoCs, reflecting this chip's reduced peripheral mix.

## Important APIs/Data Structures
- `r8a7794_core_clks[]` models `extal` plus `usb_extal`, PLL0/PLL1/PLL3, base clocks for ADSP/SDH/SD0/QSPI/RCAN, fixed outputs, and DIV6 clocks for SD/MMC.
- `r8a7794_mod_clks[]` carries the SoC's gated modules, including display/media, serial, SDHI/MMC, DMA, and audio-related blocks.
- `r8a7794_crit_mod_clks[]` preserves critical watchdog and interrupt-controller availability.
- `cpg_pll_configs[4]` is a smaller PLL table indexed only by bits 14 and 13 because bit 19 is effectively fixed in this hardware family.
- `r8a7794_cpg_mssr_info` exports the description to the common layer.

## Control Flow
- `r8a7794_cpg_mssr_init()` reads the mode pins and folds them into a 2-bit PLL profile index.
- It passes the selected Gen2 PLL configuration to `rcar_gen2_cpg_init()` with divisor parameter `3`.
- The common Renesas CPG/MSSR code then registers the clocks and modules defined in the metadata arrays.

## Dependencies
- Relies on `renesas-cpg-mssr.h`, `rcar-gen2-cpg.h`, and `rcar-rst.h`.
- Exports the DT clock namespace from `dt-bindings/clock/r8a7794-cpg-mssr.h`.

## Integration Points
- Consumed by the common Renesas probe path via `r8a7794_cpg_mssr_info`.
- Downstream DTS files and device drivers rely on this file for SD/MMC, serial, display/media, and CAN-related clock IDs.
- The use of `usb_extal` for RCAN is an integration detail that board designs must satisfy.

## Risks
- The reduced PLL table is compact, but any mismatch between strap interpretation and the four table rows changes the whole rate plan.
- Because this is a smaller variant of the Gen2 family, using entries copied from richer SoCs would silently expose nonexistent clocks or modules.
- Misstating critical modules can interfere with watchdog or GIC stability during low-level clock management.

## Test/Build Signals
- Clean compilation against Gen2 helpers and the binding header is the main static signal.
- Runtime validation includes successful provider registration and expected rates for ADSP, SD/MMC, timers, and media/display peripherals.
- There are no embedded tests; hardware boot and peripheral probe logs are the meaningful checks.
