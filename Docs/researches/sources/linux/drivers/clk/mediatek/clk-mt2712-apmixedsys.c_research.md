# Research: sources/linux/drivers/clk/mediatek/clk-mt2712-apmixedsys.c

## Purpose
This driver owns the MT2712 APMIXEDSYS PLL domain. It registers the core analog PLL outputs, including specialized divider tables for the ARM CA35, ARM CA72, and MM PLLs, and exposes them through a onecell clock provider.

## Important APIs/Data Structures
The important structures are the `armca35pll_div_table`, `armca72pll_div_table`, `mmpll_div_table`, and the `plls[]` array built from the local `PLL`/`PLL_B` macros. Probe/remove are implemented by `clk_mt2712_apmixed_probe()` and `clk_mt2712_apmixed_remove()`.

## Control Flow
Probe allocates onecell storage for `CLK_APMIXED_NR_CLK`, registers all PLLs with `mtk_clk_register_plls()`, and publishes them via `of_clk_add_hw_provider()`. On failure it unwinds PLL registration and frees the clock data; remove deletes the provider, unregisters PLLs, and frees the allocation.

## Dependencies
The file depends on `clk-pll.h`, `clk-mtk.h`, MT2712 dt-binding IDs, and the generic MediaTek PLL registration framework. The divider-table-enabled PLL entries rely on the PLL core honoring frequency thresholds encoded in `struct mtk_pll_div_table`.

## Integration Points
This provider feeds the MT2712 top clock driver and therefore the rest of the MT2712 subsystem drivers. The named PLL outputs such as `mainpll`, `univpll`, `vencpll`, `vcodecpll`, and CPU PLLs become parents for top-level factors and muxes elsewhere.

## Risks
Wrong PLL metadata here propagates into the entire SoC clock tree. Because the driver manually manages allocation and rollback instead of using the simpler descriptor-based probe path, partial-failure handling must remain correct.

## Test/Build Signals
The main signals are successful PLL registration and OF provider publication for `mediatek,mt2712-apmixedsys`. Runtime validation is broad: if topckgen or CPU-related parents fail to resolve, this APMIXED provider is an early suspect.
