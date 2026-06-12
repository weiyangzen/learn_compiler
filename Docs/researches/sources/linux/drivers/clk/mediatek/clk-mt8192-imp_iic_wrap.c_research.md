# Research: sources/linux/drivers/clk/mediatek/clk-mt8192-imp_iic_wrap.c

## Purpose
- This file implements the MediaTek I2C wrapper clock controller for the SoC-specific block described by `clk-mt8192-imp_iic_wrap.c`.
- Its main job is to describe the clock topology in static tables so the Common Clock Framework can expose named clocks, optional resets, and clock-provider hooks to the rest of the kernel.

## Important APIs/Data Structures
- `GATE_IMP_IIC_WRAP` wraps `GATE_MTK` for set/clear gate ops.
- `imp_iic_wrap_c_clks` declares 4 clock gate entries such as `imp_iic_wrap_c_i2c10`, `imp_iic_wrap_c_i2c11`, `imp_iic_wrap_c_i2c12`, ... and ties them to parents such as `infra_i2c0`.
- `imp_iic_wrap_e_clks` declares 1 clock gate entries such as `imp_iic_wrap_e_i2c3` and ties them to parents such as `infra_i2c0`.
- `imp_iic_wrap_n_clks` declares 2 clock gate entries such as `imp_iic_wrap_n_i2c0`, `imp_iic_wrap_n_i2c6` and ties them to parents such as `infra_i2c0`.
- `imp_iic_wrap_s_clks` declares 3 clock gate entries such as `imp_iic_wrap_s_i2c7`, `imp_iic_wrap_s_i2c8`, `imp_iic_wrap_s_i2c9` and ties them to parents such as `infra_i2c0`.
- `imp_iic_wrap_w_clks` declares 1 clock gate entries such as `imp_iic_wrap_w_i2c5` and ties them to parents such as `infra_i2c0`.
- `imp_iic_wrap_c_desc` drives `imp_iic_wrap_c_clks`.
- `imp_iic_wrap_e_desc` drives `imp_iic_wrap_e_clks`.
- `imp_iic_wrap_n_desc` drives `imp_iic_wrap_n_clks`.
- `imp_iic_wrap_s_desc` drives `imp_iic_wrap_s_clks`.

## Control Flow
- Probe and remove are delegated to `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`, so the descriptor selected from the match table drives registration.
- Runtime selection is driven by `6` compatible entries and `6` descriptor objects, so the same driver can publish different clock subsets for sibling hardware blocks.

## Dependencies
- Uses dt-binding clock or reset IDs from `dt-bindings/clock/mt8192-clk.h`.
- Relies on common MediaTek clock helpers from `clk-mtk.h`, `clk-gate.h`.
- Hooks into generic kernel frameworks through `linux/clk-provider.h`, `linux/mod_devicetable.h`, `linux/platform_device.h`.

## Integration Points
- The match table binds the driver to device tree compatibles `mediatek,mt8192-imp_iic_wrap_c`, `mediatek,mt8192-imp_iic_wrap_e`, `mediatek,mt8192-imp_iic_wrap_n`, `mediatek,mt8192-imp_iic_wrap_s`, `mediatek,mt8192-imp_iic_wrap_w`, `mediatek,mt8192-imp_iic_wrap_ws`.
- Downstream functional IP blocks consume the clock IDs exported here through the Common Clock Framework and the dt-binding constants named in the header includes.

## Risks
- The largest maintenance risk is table drift: a wrong gate bit, parent name, compatible string, or reset offset compiles cleanly but can leave the hardware block ungated, unclocked, or mismatched to device tree.
- This file opts into parent-enable or rate-propagation semantics for some clocks, which means integration bugs can propagate past the local gate and disturb upstream providers.

## Test/Build Signals
- A build signal is that the file is a self-contained platform driver with `MODULE_DEVICE_TABLE()` and `module_platform_driver()` declarations, so it should compile and link without auxiliary glue in this subset.
- Runtime success is indicated by `mtk_clk_simple_probe()` or the local probe routine registering the expected descriptor without hitting OF-match or allocation failures.
