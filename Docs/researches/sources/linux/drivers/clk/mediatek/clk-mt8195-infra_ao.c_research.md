# Research: sources/linux/drivers/clk/mediatek/clk-mt8195-infra_ao.c

## Purpose
- This file implements the MediaTek always-on infrastructure clock controller for the SoC-specific block described by `clk-mt8195-infra_ao.c`.
- Its main job is to describe the clock topology in static tables so the Common Clock Framework can expose named clocks, optional resets, and clock-provider hooks to the rest of the kernel.

## Important APIs/Data Structures
- `GATE_INFRA_AO0_FLAGS` wraps `GATE_MTK` for set/clear gate ops.
- `GATE_INFRA_AO0` wraps `GATE_MTK` for set/clear gate ops.
- `GATE_INFRA_AO1_FLAGS` wraps `GATE_MTK` for set/clear gate ops.
- `GATE_INFRA_AO1` wraps `GATE_MTK` for set/clear gate ops.
- `infra_ao_clks` declares 94 clock gate entries such as `infra_ao_pmic_tmr`, `infra_ao_pmic_ap`, `infra_ao_pmic_md`, ... and ties them to parents such as `clk26m`, `clk32k`, `fpc`, `mem_466m`, ....
- `infra_ao_desc` drives `infra_ao_clks`, attaches reset metadata.
- `infra_ao_rst_desc` carries reset-bank information for this clock block.
- `infra_ao_rst_ofs` lists reset register offsets `INFRA_RST0_SET_OFFSET, INFRA_RST1_SET_OFFSET, INFRA_RST2_SET_OFFSET, INFRA_RST3_SET_OFFSET, INFRA_RST4_SET_OFFSET` used by the reset descriptor.
- `infra_ao_idx_map` lists reset register offsets `[MT8195_INFRA_RST0_THERM_CTRL_SWRST] = 0 * RST_NR_PER_BANK + 0, [MT8195_INFRA_RST2_USBSIF_P1_SWRST] = 2 * RST_NR_PER_BANK + 18, [MT8195_INFRA_RST2_PCIE_P0_SWRST] = 2 * RST_NR_PER_BANK + 26, [MT8195_INFRA_RST2_PCIE_P1_SWRST] = 2 * RST_NR_PER_BANK + 27, [MT8195_INFRA_RST3_THERM_CTRL_PTP_SWRST] = 3 * RST_NR_PER_BANK + 5, [MT8195_INFRA_RST4_THERM_CTRL_MCU_SWRST] = 4 * RST_NR_PER_BANK + 10` used by the reset descriptor.

## Control Flow
- Probe and remove are delegated to `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`, so the descriptor selected from the match table drives registration.
- Runtime selection is driven by a single compatible match and `1` descriptor object for this hardware block.

## Dependencies
- Uses dt-binding clock or reset IDs from `dt-bindings/clock/mt8195-clk.h`, `dt-bindings/reset/mt8195-resets.h`.
- Relies on common MediaTek clock helpers from `clk-gate.h`, `clk-mtk.h`.
- Hooks into generic kernel frameworks through `linux/clk-provider.h`, `linux/platform_device.h`.
- Reset support depends on the MediaTek reset descriptor layout matching the register offsets encoded in this file.

## Integration Points
- The match table binds the driver to device tree compatibles `mediatek,mt8195-infracfg_ao`.
- Downstream functional IP blocks consume the clock IDs exported here through the Common Clock Framework and the dt-binding constants named in the header includes.
- When a reset descriptor is attached, the same provider also services reset lookups for the relevant multimedia or infrastructure sub-block.

## Risks
- The largest maintenance risk is table drift: a wrong gate bit, parent name, compatible string, or reset offset compiles cleanly but can leave the hardware block ungated, unclocked, or mismatched to device tree.
- Reset metadata increases coupling to register layout, so a stale reset bank or index map can cause resets to target the wrong submodule.

## Test/Build Signals
- A build signal is that the file is a self-contained platform driver with `MODULE_DEVICE_TABLE()` and `module_platform_driver()` declarations, so it should compile and link without auxiliary glue in this subset.
- Runtime success is indicated by `mtk_clk_simple_probe()` or the local probe routine registering the expected descriptor without hitting OF-match or allocation failures.
- Where reset data is present, consumers being able to acquire both clocks and resets from the same provider is an additional integration check.
