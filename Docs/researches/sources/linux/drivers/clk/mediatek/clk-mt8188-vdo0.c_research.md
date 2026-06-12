# Research: sources/linux/drivers/clk/mediatek/clk-mt8188-vdo0.c

## Purpose
- This file implements the MediaTek video output clock controller for the SoC-specific block described by `clk-mt8188-vdo0.c`.
- Its main job is to describe the clock topology in static tables so the Common Clock Framework can expose named clocks, optional resets, and clock-provider hooks to the rest of the kernel.

## Important APIs/Data Structures
- `GATE_VDO0_0` wraps `GATE_MTK` for set/clear gate ops.
- `GATE_VDO0_1` wraps `GATE_MTK` for set/clear gate ops.
- `GATE_VDO0_2` wraps `GATE_MTK` for set/clear gate ops.
- `GATE_VDO0_2_FLAGS` wraps `GATE_MTK` for set/clear gate ops.
- `vdo0_clks` declares 33 clock gate entries such as `vdo0_disp_ovl0`, `vdo0_fake_eng0`, `vdo0_disp_ccorr0`, ... and ties them to parents such as `top_dsi_occ`, `top_edp`, `top_vpp`.
- `vdo0_desc` drives `vdo0_clks`.

## Control Flow
- Probe and remove are delegated to `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`, so the descriptor selected from the match table drives registration.
- Runtime selection is driven by a single compatible match and `1` descriptor object for this hardware block.

## Dependencies
- Uses dt-binding clock or reset IDs from `dt-bindings/clock/mediatek,mt8188-clk.h`.
- Relies on common MediaTek clock helpers from `clk-gate.h`, `clk-mtk.h`.
- Hooks into generic kernel frameworks through `linux/clk-provider.h`, `linux/mod_devicetable.h`, `linux/platform_device.h`.

## Integration Points
- Downstream functional IP blocks consume the clock IDs exported here through the Common Clock Framework and the dt-binding constants named in the header includes.

## Risks
- The largest maintenance risk is table drift: a wrong gate bit, parent name, compatible string, or reset offset compiles cleanly but can leave the hardware block ungated, unclocked, or mismatched to device tree.
- This file opts into parent-enable or rate-propagation semantics for some clocks, which means integration bugs can propagate past the local gate and disturb upstream providers.

## Test/Build Signals
- A build signal is that the file is a self-contained platform driver with `MODULE_DEVICE_TABLE()` and `module_platform_driver()` declarations, so it should compile and link without auxiliary glue in this subset.
- Runtime success is indicated by `mtk_clk_simple_probe()` or the local probe routine registering the expected descriptor without hitting OF-match or allocation failures.
