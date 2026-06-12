# Research: sources/linux/drivers/clk/pxa/clk-pxa.c

## Purpose
Common infrastructure for PXA clocks, especially CKEN-style composite clocks and the low-level helpers used when changing PXA2xx core PLL frequencies.

## Important APIs/Data Structures
- `struct pxa_clk` combines low-power and high-power fixed-factor models with a gate and an optional low-power-state selector.
- `clk_pxa_cken_init()` turns `struct desc_clk_cken` tables into composite clocks with mux, rate, and gate stages.
- `clkdev_pxa_register()` stores clocks in the exported one-cell array and optionally adds clkdev aliases.
- `pxa2xx_core_turbo_switch()` updates coprocessor clock configuration bits to enter or leave turbo mode.
- `pxa2xx_cpll_change()` performs the delicate SDRAM-refresh and CCCR update sequence needed when changing the CPU PLL rate.
- `pxa2xx_determine_rate()` picks the closest supported CPU PLL rate from a per-SoC frequency table.

## Control Flow
SoC-specific files first register base/root clocks, then call `clk_pxa_cken_init()` with their CKEN descriptor table, and finally publish the one-cell provider through `clk_pxa_dt_common_init()`. Rate changes on PXA2xx CPU PLL clocks eventually funnel through `pxa2xx_cpll_change()`, which adjusts memory refresh timing around the hardware frequency change sequence.

## Dependencies
Depends on the common clock framework, clkdev aliases, low-level PXA coprocessor instructions, and SDRAM controller access via `pxa_smemc_get_mdrefr()`.

## Integration Points
Shared by `clk-pxa25x.c` and `clk-pxa27x.c` to build CKEN peripheral clocks and to implement CPU/core frequency changes in a way that keeps memory timing coherent.

## Risks
The PLL-change path uses inline assembly and direct SDRAM-controller programming, so even small mistakes can hang the machine mid-switch. CKEN clocks multiplex low-power and high-power parents implicitly, which means consumer-visible rates can depend on CPU power state rather than explicit parent changes.

## Test/Build Signals
Build coverage spans all PXA family clock files. Runtime validation should include CKEN peripheral enablement, correct clkdev alias resolution, and careful CPU frequency-switch testing on hardware that exercises `pxa2xx_cpll_change()`.
