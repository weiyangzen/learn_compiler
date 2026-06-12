# Research: sources/linux/drivers/clk/mediatek/clk-mt8195-cam.c

## Purpose
- This file implements the MediaTek camera subsystem clock controller for the SoC-specific block described by `clk-mt8195-cam.c`.
- Its main job is to describe the clock topology in static tables so the Common Clock Framework can expose named clocks, optional resets, and clock-provider hooks to the rest of the kernel.

## Important APIs/Data Structures
- `GATE_CAM` wraps `GATE_MTK` for set/clear gate ops.
- `cam_clks` declares 23 clock gate entries such as `cam_larb13`, `cam_larb14`, `cam_main_cam`, ... and ties them to parents such as `top_cam`.
- `cam_mraw_clks` declares 6 clock gate entries such as `cam_mraw_larbx`, `cam_mraw_camtg`, `cam_mraw_mraw0`, ... and ties them to parents such as `top_cam`.
- `cam_rawa_clks` declares 3 clock gate entries such as `cam_rawa_larbx`, `cam_rawa_cam`, `cam_rawa_camtg` and ties them to parents such as `top_cam`.
- `cam_rawb_clks` declares 3 clock gate entries such as `cam_rawb_larbx`, `cam_rawb_cam`, `cam_rawb_camtg` and ties them to parents such as `top_cam`.
- `cam_yuva_clks` declares 3 clock gate entries such as `cam_yuva_larbx`, `cam_yuva_cam`, `cam_yuva_camtg` and ties them to parents such as `top_cam`.
- `cam_desc` drives `cam_clks`.
- `cam_mraw_desc` drives `cam_mraw_clks`.
- `cam_rawa_desc` drives `cam_rawa_clks`.
- `cam_rawb_desc` drives `cam_rawb_clks`.

## Control Flow
- Probe and remove are delegated to `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`, so the descriptor selected from the match table drives registration.
- Runtime selection is driven by `6` compatible entries and `6` descriptor objects, so the same driver can publish different clock subsets for sibling hardware blocks.

## Dependencies
- Uses dt-binding clock or reset IDs from `dt-bindings/clock/mt8195-clk.h`.
- Relies on common MediaTek clock helpers from `clk-gate.h`, `clk-mtk.h`.
- Hooks into generic kernel frameworks through `linux/clk-provider.h`, `linux/platform_device.h`.

## Integration Points
- The match table binds the driver to device tree compatibles `mediatek,mt8195-camsys`, `mediatek,mt8195-camsys_mraw`, `mediatek,mt8195-camsys_rawa`, `mediatek,mt8195-camsys_rawb`, `mediatek,mt8195-camsys_yuva`, `mediatek,mt8195-camsys_yuvb`.
- Downstream functional IP blocks consume the clock IDs exported here through the Common Clock Framework and the dt-binding constants named in the header includes.

## Risks
- The largest maintenance risk is table drift: a wrong gate bit, parent name, compatible string, or reset offset compiles cleanly but can leave the hardware block ungated, unclocked, or mismatched to device tree.

## Test/Build Signals
- A build signal is that the file is a self-contained platform driver with `MODULE_DEVICE_TABLE()` and `module_platform_driver()` declarations, so it should compile and link without auxiliary glue in this subset.
- Runtime success is indicated by `mtk_clk_simple_probe()` or the local probe routine registering the expected descriptor without hitting OF-match or allocation failures.
