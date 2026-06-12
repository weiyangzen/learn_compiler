# Research: sources/linux/drivers/clk/mediatek/clk-mt8188-vdec.c

## Purpose
- This file implements the MediaTek video decoder clock controller for the SoC-specific block described by `clk-mt8188-vdec.c`.
- Its main job is to describe the clock topology in static tables so the Common Clock Framework can expose named clocks, optional resets, and clock-provider hooks to the rest of the kernel.

## Important APIs/Data Structures
- `GATE_VDEC0` wraps `GATE_MTK` for set/clear gate ops.
- `GATE_VDEC1` wraps `GATE_MTK` for set/clear gate ops.
- `GATE_VDEC2` wraps `GATE_MTK` for set/clear gate ops.
- `vdec1_clks` declares 7 clock gate entries such as `vdec1_soc_vdec`, `vdec1_soc_vdec_active`, `vdec1_soc_vdec_eng`, ... and ties them to parents such as `top_vdec`.
- `vdec2_clks` declares 5 clock gate entries such as `vdec2_vdec`, `vdec2_vdec_active`, `vdec2_vdec_eng`, ... and ties them to parents such as `top_vdec`.
- `vdec1_desc` drives `vdec1_clks`.
- `vdec2_desc` drives `vdec2_clks`.

## Control Flow
- Probe and remove are delegated to `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`, so the descriptor selected from the match table drives registration.
- Runtime selection is driven by `2` compatible entries and `2` descriptor objects, so the same driver can publish different clock subsets for sibling hardware blocks.

## Dependencies
- Uses dt-binding clock or reset IDs from `dt-bindings/clock/mediatek,mt8188-clk.h`.
- Relies on common MediaTek clock helpers from `clk-gate.h`, `clk-mtk.h`.
- Hooks into generic kernel frameworks through `linux/clk-provider.h`, `linux/platform_device.h`.

## Integration Points
- The match table binds the driver to device tree compatibles `mediatek,mt8188-vdecsys-soc`, `mediatek,mt8188-vdecsys`.
- Downstream functional IP blocks consume the clock IDs exported here through the Common Clock Framework and the dt-binding constants named in the header includes.

## Risks
- The largest maintenance risk is table drift: a wrong gate bit, parent name, compatible string, or reset offset compiles cleanly but can leave the hardware block ungated, unclocked, or mismatched to device tree.

## Test/Build Signals
- A build signal is that the file is a self-contained platform driver with `MODULE_DEVICE_TABLE()` and `module_platform_driver()` declarations, so it should compile and link without auxiliary glue in this subset.
- Runtime success is indicated by `mtk_clk_simple_probe()` or the local probe routine registering the expected descriptor without hitting OF-match or allocation failures.
