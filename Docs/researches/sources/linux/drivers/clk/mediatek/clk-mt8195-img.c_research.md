# Research: sources/linux/drivers/clk/mediatek/clk-mt8195-img.c

## Purpose
- This file implements the MediaTek image subsystem clock controller for the SoC-specific block described by `clk-mt8195-img.c`.
- Its main job is to describe the clock topology in static tables so the Common Clock Framework can expose named clocks, optional resets, and clock-provider hooks to the rest of the kernel.

## Important APIs/Data Structures
- `GATE_IMG` wraps `GATE_MTK` for set/clear gate ops.
- `img_clks` declares 11 clock gate entries such as `img_larb9`, `img_traw0`, `img_traw1`, ... and ties them to parents such as `top_img`.
- `img1_dip_top_clks` declares 2 clock gate entries such as `img1_dip_top_larb10`, `img1_dip_top_dip_top` and ties them to parents such as `top_img`.
- `img1_dip_nr_clks` declares 2 clock gate entries such as `img1_dip_nr_reserve`, `img1_dip_nr_dip_nr` and ties them to parents such as `top_img`.
- `img1_wpe_clks` declares 2 clock gate entries such as `img1_wpe_larb11`, `img1_wpe_wpe` and ties them to parents such as `top_img`.
- `img_desc` drives `img_clks`.
- `img1_dip_top_desc` drives `img1_dip_top_clks`.
- `img1_dip_nr_desc` drives `img1_dip_nr_clks`.
- `img1_wpe_desc` drives `img1_wpe_clks`.

## Control Flow
- Probe and remove are delegated to `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`, so the descriptor selected from the match table drives registration.
- Runtime selection is driven by `4` compatible entries and `4` descriptor objects, so the same driver can publish different clock subsets for sibling hardware blocks.

## Dependencies
- Uses dt-binding clock or reset IDs from `dt-bindings/clock/mt8195-clk.h`.
- Relies on common MediaTek clock helpers from `clk-gate.h`, `clk-mtk.h`.
- Hooks into generic kernel frameworks through `linux/clk-provider.h`, `linux/platform_device.h`.

## Integration Points
- The match table binds the driver to device tree compatibles `mediatek,mt8195-imgsys`, `mediatek,mt8195-imgsys1_dip_top`, `mediatek,mt8195-imgsys1_dip_nr`, `mediatek,mt8195-imgsys1_wpe`.
- Downstream functional IP blocks consume the clock IDs exported here through the Common Clock Framework and the dt-binding constants named in the header includes.

## Risks
- The largest maintenance risk is table drift: a wrong gate bit, parent name, compatible string, or reset offset compiles cleanly but can leave the hardware block ungated, unclocked, or mismatched to device tree.

## Test/Build Signals
- A build signal is that the file is a self-contained platform driver with `MODULE_DEVICE_TABLE()` and `module_platform_driver()` declarations, so it should compile and link without auxiliary glue in this subset.
- Runtime success is indicated by `mtk_clk_simple_probe()` or the local probe routine registering the expected descriptor without hitting OF-match or allocation failures.
