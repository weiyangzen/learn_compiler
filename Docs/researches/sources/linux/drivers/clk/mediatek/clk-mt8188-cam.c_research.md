# Research: sources/linux/drivers/clk/mediatek/clk-mt8188-cam.c

## Purpose
- This file implements the MediaTek camera subsystem clock controller for the SoC-specific block described by `clk-mt8188-cam.c`.
- Its main job is to describe the clock topology in static tables so the Common Clock Framework can expose named clocks, optional resets, and clock-provider hooks to the rest of the kernel.

## Important APIs/Data Structures
- `GATE_CAM` wraps `GATE_MTK` for set/clear gate ops.
- `cam_main_clks` declares 25 clock gate entries such as `cam_main_larb13`, `cam_main_larb14`, `cam_main_cam`, ... and ties them to parents such as `top_cam`.
- `cam_rawa_clks` declares 3 clock gate entries such as `cam_rawa_larbx`, `cam_rawa_cam`, `cam_rawa_camtg` and ties them to parents such as `top_cam`.
- `cam_rawb_clks` declares 3 clock gate entries such as `cam_rawb_larbx`, `cam_rawb_cam`, `cam_rawb_camtg` and ties them to parents such as `top_cam`.
- `cam_yuva_clks` declares 3 clock gate entries such as `cam_yuva_larbx`, `cam_yuva_cam`, `cam_yuva_camtg` and ties them to parents such as `top_cam`.
- `cam_yuvb_clks` declares 3 clock gate entries such as `cam_yuvb_larbx`, `cam_yuvb_cam`, `cam_yuvb_camtg` and ties them to parents such as `top_cam`.
- `cam_main_desc` drives `cam_main_clks`.
- `cam_rawa_desc` drives `cam_rawa_clks`, attaches reset metadata.
- `cam_rawb_desc` drives `cam_rawb_clks`, attaches reset metadata.
- `cam_yuva_desc` drives `cam_yuva_clks`, attaches reset metadata.
- `cam_sys_rst_desc` carries reset-bank information for this clock block.
- `cam_sys_rst_ofs` lists reset register offsets `CAM_SYS_SMI_LARB_RST_OFF` used by the reset descriptor.

## Control Flow
- Probe and remove are delegated to `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`, so the descriptor selected from the match table drives registration.
- Runtime selection is driven by `5` compatible entries and `5` descriptor objects, so the same driver can publish different clock subsets for sibling hardware blocks.

## Dependencies
- Uses dt-binding clock or reset IDs from `dt-bindings/clock/mediatek,mt8188-clk.h`.
- Relies on common MediaTek clock helpers from `clk-gate.h`, `clk-mtk.h`.
- Hooks into generic kernel frameworks through `linux/clk-provider.h`, `linux/platform_device.h`.
- Reset support depends on the MediaTek reset descriptor layout matching the register offsets encoded in this file.

## Integration Points
- The match table binds the driver to device tree compatibles `mediatek,mt8188-camsys`, `mediatek,mt8188-camsys-rawa`, `mediatek,mt8188-camsys-rawb`, `mediatek,mt8188-camsys-yuva`, `mediatek,mt8188-camsys-yuvb`.
- Downstream functional IP blocks consume the clock IDs exported here through the Common Clock Framework and the dt-binding constants named in the header includes.
- When a reset descriptor is attached, the same provider also services reset lookups for the relevant multimedia or infrastructure sub-block.

## Risks
- The largest maintenance risk is table drift: a wrong gate bit, parent name, compatible string, or reset offset compiles cleanly but can leave the hardware block ungated, unclocked, or mismatched to device tree.
- Reset metadata increases coupling to register layout, so a stale reset bank or index map can cause resets to target the wrong submodule.

## Test/Build Signals
- A build signal is that the file is a self-contained platform driver with `MODULE_DEVICE_TABLE()` and `module_platform_driver()` declarations, so it should compile and link without auxiliary glue in this subset.
- Runtime success is indicated by `mtk_clk_simple_probe()` or the local probe routine registering the expected descriptor without hitting OF-match or allocation failures.
- Where reset data is present, consumers being able to acquire both clocks and resets from the same provider is an additional integration check.
