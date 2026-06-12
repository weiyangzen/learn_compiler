# Research: sources/linux/drivers/clk/renesas/r8a7790-cpg-mssr.c

## Purpose
- Implements the Gen2 CPG/MSSR description for the `r8a7790` SoC.
- Defines both the core clock tree and a broad MSSR module inventory used by the shared Renesas Gen2 clock code.

## Important APIs/Data Structures
- `r8a7790_core_clks[]` models the Gen2 structure around `extal` and `usb_extal`, PLL0/PLL1/PLL3, base clocks such as `z`, `lb`, `adsp`, `sdh`, `sd0`, `sd1`, `qspi`, and `rcan`, plus fixed outputs and DIV6 clocks.
- `r8a7790_mod_clks[]` is a large module map covering media, DMA, timers, serial, SD/MMC, display, audio, and SCU blocks.
- `r8a7790_crit_mod_clks[]` identifies the watchdog and interrupt-controller side of the module map as critical.
- `cpg_pll_configs[8]` stores Gen2 PLL profiles selected from mode bits 14, 13, and 19.
- `r8a7790_cpg_mssr_info` exports the arrays and Gen2 callbacks.

## Control Flow
- `r8a7790_cpg_mssr_init()` reads the mode pins and derives an index into the 8-entry PLL table.
- The chosen `struct rcar_gen2_cpg_pll_config` is passed to `rcar_gen2_cpg_init()` with the SoC-specific divisor parameter `2`.
- After initialization, the common Gen2 clock code registers the core clocks and module gates described by `r8a7790_cpg_mssr_info`.

## Dependencies
- Depends on `renesas-cpg-mssr.h` and `rcar-gen2-cpg.h` for the Gen2 core/module abstractions.
- Uses `rcar_rst_read_mode_pins()` from `rcar-rst.h`.
- Exports DT clocks defined in `dt-bindings/clock/r8a7790-cpg-mssr.h`.

## Integration Points
- The file integrates through the shared Renesas probe path using the exported `r8a7790_cpg_mssr_info`.
- Device Tree consumers for USB-referenced RCAN, SD/MMC, display/media, and audio modules all depend on this mapping.
- SCU and SSI-style module chains in the module table become parent-child relationships inside the MSSR framework.

## Risks
- Gen2 base clocks rely heavily on `CLK_TYPE_GEN2_*` behavior, so changes in shared helper semantics can affect this file without local edits.
- The module list is dense and includes many chained module IDs; one bad parent or missing entry can disable several peripherals.
- PLL-mode decoding is compact but global in impact, so any mismatch against datasheet strap definitions skews the whole clock plan.

## Test/Build Signals
- Must compile against the Gen2 CPG helper interfaces and DT binding header.
- Healthy boot signal is successful registration of the clock provider with expected timer, SDHI/MMC, and display/media clocks.
- There is no in-file test harness; validation is by kernel boot logs and peripheral probe success.
