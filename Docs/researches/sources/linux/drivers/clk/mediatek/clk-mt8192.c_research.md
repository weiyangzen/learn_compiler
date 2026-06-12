# Research: sources/linux/drivers/clk/mediatek/clk-mt8192.c

## Purpose
- This file implements the MediaTek main SoC clock controller for the SoC-specific block described by `clk-mt8192.c`.
- Its main job is to describe the clock topology in static tables so the Common Clock Framework can expose named clocks, optional resets, and clock-provider hooks to the rest of the kernel.

## Important APIs/Data Structures
- The file declares `1` fixed-clock roots through `struct mtk_fixed_clk` tables.
- It declares `72` fixed-factor derived clocks through `struct mtk_fixed_factor` tables.
- It uses `struct mtk_mux` or `struct mtk_composite` tables to describe parent selection and divider programming for top-level clock routing.
- `GATE_INFRA0` wraps `GATE_MTK` for set/clear gate ops.
- `GATE_INFRA1_FLAGS` wraps `GATE_MTK` for set/clear gate ops.
- `GATE_INFRA1` wraps `GATE_MTK` for set/clear gate ops.
- `GATE_INFRA2` wraps `GATE_MTK` for set/clear gate ops.
- `infra_clks` declares 121 clock gate entries such as `infra_pmic_tmr`, `infra_pmic_ap`, `infra_pmic_md`, ... and ties them to parents such as `aes_ufsfde_sel`, `axi_sel`, `clk26m`, `dpmaif_main_sel`, ....
- `peri_clks` declares 1 clock gate entries such as `peri_periaxi` and ties them to parents such as `axi_sel`.
- `top_clks` declares 2 clock gate entries such as `ssusb_top_ref`, `ssusb_phy_ref` and ties them to parents such as `clk26m`.
- `top_fixed_clks` provides 1 fixed-rate root clocks for this provider.
- `top_divs` provides 72 derived fixed-factor clocks layered on top of PLL or oscillator parents.
- `infra_desc` drives `infra_clks`, attaches reset metadata.
- `peri_desc` drives `peri_clks`.
- `topck_desc` drives `top_clks`, exports fixed clocks via `top_fixed_clks`, exports factor clocks via `top_divs`, registers muxes from `top_mtk_muxes`, registers composite clocks from `top_muxes`, adds an MFG mux notifier hook.
- `clk_rst_desc` carries reset-bank information for this clock block.
- `infra_ao_rst_ofs` lists reset register offsets `INFRA_RST0_SET_OFFSET, INFRA_RST1_SET_OFFSET, INFRA_RST2_SET_OFFSET, INFRA_RST3_SET_OFFSET, INFRA_RST4_SET_OFFSET` used by the reset descriptor.
- `infra_ao_idx_map` lists reset register offsets `[MT8192_INFRA_RST0_THERM_CTRL_SWRST] = 0 * RST_NR_PER_BANK + 0, [MT8192_INFRA_RST2_PEXTP_PHY_SWRST] = 2 * RST_NR_PER_BANK + 15, [MT8192_INFRA_RST3_THERM_CTRL_PTP_SWRST] = 3 * RST_NR_PER_BANK + 5, [MT8192_INFRA_RST4_PCIE_TOP_SWRST] = 4 * RST_NR_PER_BANK + 1, [MT8192_INFRA_RST4_THERM_CTRL_MCU_SWRST] = 4 * RST_NR_PER_BANK + 12` used by the reset descriptor.

## Control Flow
- The file relies on `mtk_clk_simple_probe()` with richer `mtk_clk_desc` payloads, letting the common helper register fixed clocks, factors, muxes, composites, gates, reset data, and the MFG notifier from one descriptor.
- Runtime selection is driven by `3` compatible entries and `3` descriptor objects, so the same driver can publish different clock subsets for sibling hardware blocks.

## Dependencies
- Uses dt-binding clock or reset IDs from `dt-bindings/clock/mt8192-clk.h`, `dt-bindings/reset/mt8192-resets.h`.
- Relies on common MediaTek clock helpers from `clk-gate.h`, `clk-mtk.h`, `clk-mux.h`.
- Hooks into generic kernel frameworks through `linux/clk.h`, `linux/delay.h`, `linux/mfd/syscon.h`, `linux/mod_devicetable.h`, `linux/platform_device.h`, ... .
- Reset support depends on the MediaTek reset descriptor layout matching the register offsets encoded in this file.

## Integration Points
- The match table binds the driver to device tree compatibles `mediatek,mt8192-infracfg`, `mediatek,mt8192-pericfg`, `mediatek,mt8192-topckgen`.
- Downstream functional IP blocks consume the clock IDs exported here through the Common Clock Framework and the dt-binding constants named in the header includes.
- When a reset descriptor is attached, the same provider also services reset lookups for the relevant multimedia or infrastructure sub-block.

## Risks
- Top-level clock description drift is high impact here because a wrong parent list, divider description, or mux bypass source can break large portions of the SoC clock tree rather than a single peripheral block.
- Reset metadata increases coupling to register layout, so a stale reset bank or index map can cause resets to target the wrong submodule.
- This file opts into parent-enable or rate-propagation semantics for some clocks, which means integration bugs can propagate past the local gate and disturb upstream providers.
- The explicit MFG mux notifier protects rate changes, but it also means notifier registration and bypass-index assumptions must stay aligned with the mux table.

## Test/Build Signals
- A build signal is that the file is a self-contained platform driver with `MODULE_DEVICE_TABLE()` and `module_platform_driver()` declarations, so it should compile and link without auxiliary glue in this subset.
- Runtime success is indicated by `mtk_clk_simple_probe()` or the local probe routine registering the expected descriptor without hitting OF-match or allocation failures.
- Where reset data is present, consumers being able to acquire both clocks and resets from the same provider is an additional integration check.
