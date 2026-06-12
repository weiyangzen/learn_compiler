# Research: sources/linux/drivers/clk/mediatek/clk-mt8188-wpe.c

## Purpose
- This file implements the MediaTek warp engine clock controller for the SoC-specific block described by `clk-mt8188-wpe.c`.
- Its main job is to describe the clock topology in static tables so the Common Clock Framework can expose named clocks, optional resets, and clock-provider hooks to the rest of the kernel.

## Important APIs/Data Structures
- `GATE_WPE_TOP` wraps `GATE_MTK` for inverted no-setclr gate ops.
- `GATE_WPE_VPP0_0` wraps `GATE_MTK` for inverted no-setclr gate ops.
- `GATE_WPE_VPP0_1` wraps `GATE_MTK` for inverted no-setclr gate ops.
- `wpe_top_clks` declares 4 clock gate entries such as `wpe_wpe_vpp0`, `wpe_smi_larb7`, `wpe_wpesys_event_tx`, ... and ties them to parents such as `top_wpe_vpp`.
- `wpe_vpp0_clks` declares 23 clock gate entries such as `wpe_vpp0_vgen`, `wpe_vpp0_ext`, `wpe_vpp0_vfc`, ... and ties them to parents such as `top_img`.
- `wpe_top_desc` drives `wpe_top_clks`.
- `wpe_vpp0_desc` drives `wpe_vpp0_clks`.

## Control Flow
- Probe and remove are delegated to `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`, so the descriptor selected from the match table drives registration.
- Runtime selection is driven by `2` compatible entries and `2` descriptor objects, so the same driver can publish different clock subsets for sibling hardware blocks.

## Dependencies
- Uses dt-binding clock or reset IDs from `dt-bindings/clock/mediatek,mt8188-clk.h`.
- Relies on common MediaTek clock helpers from `clk-gate.h`, `clk-mtk.h`.
- Hooks into generic kernel frameworks through `linux/clk-provider.h`, `linux/mod_devicetable.h`, `linux/platform_device.h`.

## Integration Points
- The match table binds the driver to device tree compatibles `mediatek,mt8188-wpesys`, `mediatek,mt8188-wpesys-vpp0`.
- Downstream functional IP blocks consume the clock IDs exported here through the Common Clock Framework and the dt-binding constants named in the header includes.

## Risks
- The largest maintenance risk is table drift: a wrong gate bit, parent name, compatible string, or reset offset compiles cleanly but can leave the hardware block ungated, unclocked, or mismatched to device tree.

## Test/Build Signals
- A build signal is that the file is a self-contained platform driver with `MODULE_DEVICE_TABLE()` and `module_platform_driver()` declarations, so it should compile and link without auxiliary glue in this subset.
- Runtime success is indicated by `mtk_clk_simple_probe()` or the local probe routine registering the expected descriptor without hitting OF-match or allocation failures.
