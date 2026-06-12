# Research: sources/linux/drivers/clk/mediatek/clk-mt8188-img.c

## Purpose
- This file implements the MediaTek image subsystem clock controller for the SoC-specific block described by `clk-mt8188-img.c`.
- Its main job is to describe the clock topology in static tables so the Common Clock Framework can expose named clocks, optional resets, and clock-provider hooks to the rest of the kernel.

## Important APIs/Data Structures
- `GATE_IMGSYS` wraps `GATE_MTK` for set/clear gate ops.
- `imgsys_main_clks` declares 10 clock gate entries such as `imgsys_main_larb9`, `imgsys_main_traw0`, `imgsys_main_traw1`, ... and ties them to parents such as `top_img`.
- `imgsys_wpe1_clks` declares 2 clock gate entries such as `imgsys_wpe1_larb11`, `imgsys_wpe1` and ties them to parents such as `top_img`.
- `imgsys_wpe2_clks` declares 2 clock gate entries such as `imgsys_wpe2_larb11`, `imgsys_wpe2` and ties them to parents such as `top_img`.
- `imgsys_wpe3_clks` declares 2 clock gate entries such as `imgsys_wpe3_larb11`, `imgsys_wpe3` and ties them to parents such as `top_img`.
- `imgsys1_dip_top_clks` declares 2 clock gate entries such as `imgsys1_dip_larb10`, `imgsys1_dip_dip_top` and ties them to parents such as `top_img`.
- `imgsys_main_desc` drives `imgsys_main_clks`.
- `imgsys_wpe1_desc` drives `imgsys_wpe1_clks`, attaches reset metadata.
- `imgsys_wpe2_desc` drives `imgsys_wpe2_clks`, attaches reset metadata.
- `imgsys_wpe3_desc` drives `imgsys_wpe3_clks`, attaches reset metadata.
- `img_sys_rst_desc` carries reset-bank information for this clock block.
- `img_sys_rst_ofs` lists reset register offsets `IMG_SYS_SMI_LARB_RST_OFF` used by the reset descriptor.

## Control Flow
- Probe and remove are delegated to `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`, so the descriptor selected from the match table drives registration.
- Runtime selection is driven by `6` compatible entries and `6` descriptor objects, so the same driver can publish different clock subsets for sibling hardware blocks.

## Dependencies
- Uses dt-binding clock or reset IDs from `dt-bindings/clock/mediatek,mt8188-clk.h`.
- Relies on common MediaTek clock helpers from `clk-gate.h`, `clk-mtk.h`.
- Hooks into generic kernel frameworks through `linux/clk-provider.h`, `linux/platform_device.h`.
- Reset support depends on the MediaTek reset descriptor layout matching the register offsets encoded in this file.

## Integration Points
- The match table binds the driver to device tree compatibles `mediatek,mt8188-imgsys`, `mediatek,mt8188-imgsys-wpe1`, `mediatek,mt8188-imgsys-wpe2`, `mediatek,mt8188-imgsys-wpe3`, `mediatek,mt8188-imgsys1-dip-top`, `mediatek,mt8188-imgsys1-dip-nr`.
- Downstream functional IP blocks consume the clock IDs exported here through the Common Clock Framework and the dt-binding constants named in the header includes.
- When a reset descriptor is attached, the same provider also services reset lookups for the relevant multimedia or infrastructure sub-block.

## Risks
- The largest maintenance risk is table drift: a wrong gate bit, parent name, compatible string, or reset offset compiles cleanly but can leave the hardware block ungated, unclocked, or mismatched to device tree.
- Reset metadata increases coupling to register layout, so a stale reset bank or index map can cause resets to target the wrong submodule.

## Test/Build Signals
- A build signal is that the file is a self-contained platform driver with `MODULE_DEVICE_TABLE()` and `module_platform_driver()` declarations, so it should compile and link without auxiliary glue in this subset.
- Runtime success is indicated by `mtk_clk_simple_probe()` or the local probe routine registering the expected descriptor without hitting OF-match or allocation failures.
- Where reset data is present, consumers being able to acquire both clocks and resets from the same provider is an additional integration check.
