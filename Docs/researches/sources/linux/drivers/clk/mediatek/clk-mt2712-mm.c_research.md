# Research: sources/linux/drivers/clk/mediatek/clk-mt2712-mm.c

## Purpose
This file provides the MT2712 multimedia DDP clock domain. It spans three gate banks and covers a broad set of MDP, display, DSI, DPI, LVDS, and SMI clocks used by the SoC’s large multimedia subsystem.

## Important APIs/Data Structures
The important local structures are `mm0_cg_regs`, `mm1_cg_regs`, `mm2_cg_regs`, the large `mm_clks[]` array, and `mm_desc`. The driver uses a `platform_device_id` table with `mtk_clk_pdev_probe()` instead of the OF-match-data `mtk_clk_simple_probe()` style.

## Control Flow
Probe identifies `mm_desc` via `clk_mt2712_mm_id_table`, then `mtk_clk_pdev_probe()` registers the three-bank gate domain as a clock provider. Removal follows `mtk_clk_pdev_remove()`.

## Dependencies
It depends on the shared gate layer, MT2712 clock IDs, and a wide parent set from the MT2712 top clock tree: `mm_sel`, `pwm_sel`, `dsi*_lntc`, `vpll*_dpix`, `lvdstx*`, and `clk32k`.

## Integration Points
This is one of the central leaf domains under MT2712. Many display and multimedia clients will resolve their local enable gates here while relying on the top driver to supply upstream muxing and PLL-derived rates.

## Risks
The breadth of the gate table means subtle parent-name errors can break only one slice of the multimedia pipeline. The mixed platform-ID probe style is also an integration constraint: device naming must remain aligned with the ID table.

## Test/Build Signals
Signals include successful registration of the large three-bank gate set and healthy multimedia consumer probes. Display-path failures isolated to LVDS, DSI, or MDP blocks are natural clues to inspect this file’s gate metadata.
