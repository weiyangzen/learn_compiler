# Research: sources/linux/drivers/clk/mediatek/clk-mt2701-bdp.c

## Purpose
This driver provides the MT2701 BDP display/video bridge clock domain. It models two gate banks covering bridge, OSD, RLE, DI, NR, HDMI RX, and related timing clocks used by the BDPSYS block.

## Important APIs/Data Structures
The main data is in `bdp0_cg_regs`, `bdp1_cg_regs`, and the large `bdp_clks[]` array wrapped by `bdp_desc`. Gates use `mtk_clk_gate_ops_setclr_inv`, so logical enable corresponds to setting bits rather than clearing them.

## Control Flow
The driver is almost entirely data-driven. `mtk_clk_simple_probe()` consumes the `bdp_desc` selected by the `mediatek,mt2701-bdpsys` match entry, registers all listed gates, and publishes them via a onecell provider; removal is handled by `mtk_clk_simple_remove()`.

## Dependencies
It depends on the shared gate helper, MT2701 clock IDs, and parent clocks exported by the MT2701 top/main drivers such as `mm_sel`, `dpi1_sel`, `di_sel`, `osd_sel`, and several fixed HDMI-related clocks.

## Integration Points
This file sits downstream of MT2701 top-level muxes and PLL-derived clocks. The wide parent mix shows direct coupling to multimedia, HDMI, and DI clock trees defined in `clk-mt2701.c`.

## Risks
The gate table is large and heterogeneous, so parent-name mistakes would be difficult to spot during review. Inverted gate semantics increase the risk of misunderstanding status bits when debugging enable issues.

## Test/Build Signals
There are no file-local tests; the main signals are clean registration through `mtk_clk_simple_probe()` and correct enable polarity for the BDPSYS gates. Consumer probe failures in display or video bridge blocks would be strong integration clues.
