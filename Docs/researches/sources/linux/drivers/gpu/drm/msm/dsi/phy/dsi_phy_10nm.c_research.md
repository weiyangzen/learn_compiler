# Research: sources/linux/drivers/gpu/drm/msm/dsi/phy/dsi_phy_10nm.c

## Purpose

This file implements the MSM 10 nm DSI PHY and PLL backend. It registers the PLL clock tree, calculates and commits VCO/SSC programming, supports bonded master/slave PLL usecases, parses 10 nm tuning properties from device tree, and programs v3.0 PHY common/lane registers during enable and disable.

## Important APIs/Data Structures

- `struct dsi_pll_config` holds VCO, divider, SSC, and lock-detector values used while programming the PLL.
- `struct pll_10nm_cached_state` preserves VCO rate, bit clock divider, pixel clock divider, and PLL output mux state across PHY resets.
- `struct dsi_pll_10nm` embeds `clk_hw`, points back to `struct msm_dsi_phy`, stores cached state, and links to a slave PLL in bonded mode.
- `struct dsi_phy_10nm_tuning_cfg` stores parsed `vreg_ctrl` and per-lane top/bottom rescode offsets.
- Key functions include `dsi_pll_10nm_vco_set_rate()`, `dsi_pll_10nm_vco_prepare()`, `dsi_10nm_pll_save_state()`, `dsi_10nm_pll_restore_state()`, `dsi_10nm_set_usecase()`, `pll_10nm_register()`, `dsi_pll_10nm_init()`, `dsi_10nm_phy_enable()`, `dsi_10nm_phy_disable()`, and `dsi_10nm_phy_parse_dt()`.
- Exported cfgs are `dsi_phy_10nm_cfgs` and `dsi_phy_10nm_8998_cfgs`.

## Control Flow

PLL rate programming initializes defaults, derives DEC/FRAC and SSC fields from the requested VCO rate, writes frequency-independent registers, and commits calculated fields. Prepare enables bias/global clocks, deasserts resets, polls lock, enables output clocks, and marks `phy->pll_on`; unprepare shuts those paths down. Usecase setup sets PLL source/mux behavior and slave linkage through `pll_10nm_list[]`.

PHY enable calculates v3 D-PHY timings, warns if the PLL is already on, waits for REFGEN ready, deasserts digital and PLL powerdown, resets the PLL core, disables resync FIFO, selects byte-clock source, writes parsed LDO/tuning values, programs static lane swap, writes timing registers, powers all lanes, selects full-rate mode, configures PLL usecase, and applies lane settings including rescode offsets. Disable warns if the PLL remains on, disables low-power CDRX, powers down lanes and the PHY common block, and uses `wmb()` to flush writes. DT parsing validates signed rescode offsets in `[-32..31]` and maps allowed LDO drive levels from 375 mV to 500 mV.

## Dependencies

The implementation depends on Linux common clock APIs, register definitions in `dsi_phy_10nm.xml.h` and `dsi.xml.h`, polling/delay helpers, DT property APIs, and the common state/callback types from `dsi_phy.h`. It relies on the common driver to map `base`, `pll_base`, and `lane_base`, provide supplies, and expose the clock provider.

## Integration Points

`dsi_phy.c` selects these cfgs for `qcom,dsi-phy-10nm` and `qcom,dsi-phy-10nm-8998`. The PLL registration fills `provided_clocks[DSI_BYTE_PLL_CLK]` and `[DSI_PIXEL_PLL_CLK]` for DSI host clock consumers. The common enable wrapper handles regulators/runtime PM, then calls `dsi_10nm_phy_enable()`. Save/restore hooks are used when PHY reset may disturb PLL registers.

## Risks

The enable path powers all lanes and carries a TODO for computing actual lane usage and lane swap. PLL master/slave behavior depends on global `pll_10nm_list[]` being populated for both PHYs before bonded use. REFGEN polling and PLL lock sequencing are hardware-sensitive. Invalid or missing DT tuning properties fall back only for `-EINVAL`, while malformed values abort probe. The 8998 cfg uses `DSI_PHY_10NM_QUIRK_OLD_TIMINGS`, so timing/lane behavior differs by compatible.

## Test/Build Signals

Build coverage requires `CONFIG_DRM_MSM_DSI_10NM_PHY`, clock-provider APIs, and register XML definitions. Runtime validation includes successful DT parsing, clock registration, byte/pixel PLL rate setting within 1.0-3.5 GHz VCO limits, reliable PLL lock, REFGEN-ready polling success, bonded DSI master/slave behavior, modeset enable/disable without PLL-on warnings, and link stability with custom rescode/LDO tuning properties.
