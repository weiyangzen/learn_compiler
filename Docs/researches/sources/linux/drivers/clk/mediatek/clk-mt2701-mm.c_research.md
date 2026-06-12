# Research: sources/linux/drivers/clk/mediatek/clk-mt2701-mm.c

## Purpose
This file provides the MT2701 multimedia DDP clock domain. It describes two display/MM gate banks covering SMI, CMDQ, display engines, MDP blocks, DSI/DPI/HDMI paths, TVE, and related multimedia clocks.

## Important APIs/Data Structures
Important structures are `disp0_cg_regs`, `disp1_cg_regs`, the `mm_clks[]` array, and `mm_desc`. Instead of OF match data, this driver uses a `platform_device_id` table and `mtk_clk_pdev_probe()`, which is a slightly different common-probe path from most OF-matched leaf drivers.

## Control Flow
Probe resolves the descriptor from `clk_mt2701_mm_id_table` and passes it to `mtk_clk_pdev_probe()`, which registers the clock provider based on platform-device ID data. Removal is handled by `mtk_clk_pdev_remove()`.

## Dependencies
The driver depends on shared gate support, MT2701 multimedia clock IDs, and many parent clocks exported by the MT2701 top tree, including `mm_sel`, `pwm_sel`, `rtc_sel`, `dsi0_lntc_dsi`, `dpi0_sel`, `dpi1_sel`, `tve_sel`, `hdmi_sel`, and `apll_sel`.

## Integration Points
This is a major downstream consumer of the MT2701 top clock topology. It bridges high-level PLL/mux outputs to concrete display and MDP blocks, making it central to any display-pipeline bring-up on this SoC.

## Risks
The parent matrix is broad and multimedia-oriented, so mismatched parent names or mux choices can break only specific display paths and be hard to isolate. The platform-ID probe style is also slightly less explicit than OF match data and depends on correct device naming.

## Test/Build Signals
Successful build requires the platform-device ID table and MM dt-bindings to stay aligned. Runtime validation comes from DDP/MDP clients being able to enable expected clocks across both gate banks without unresolved provider lookups.
