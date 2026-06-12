# Research: sources/linux/drivers/gpu/drm/msm/dsi/phy/dsi_phy_28nm_8960.c

## Purpose

This file implements the older 8960/A-family 28 nm DSI PHY and PLL backend. It uses a distinct 27 MHz-reference PLL, a custom byte divider that drives VCO parent rate selection, 8960-specific regulator/calibration/lane programming, and a cfg for two DSI PHY instances.

## Important APIs/Data Structures

- `struct pll_28nm_cached_state` stores VCO rate and three PLL postdivider registers.
- `struct clk_bytediv` implements the special byte-clock divider backed by `PLL_CTRL_9`.
- `struct dsi_pll_28nm` embeds the VCO `clk_hw`, owning PHY pointer, and cached state.
- `get_vco_mul_factor()` maps byte clock rates to VCO multiplication factors.
- Key functions include `dsi_pll_28nm_clk_set_rate()`, `dsi_pll_28nm_vco_prepare()`, `clk_bytediv_determine_rate()`, `clk_bytediv_set_rate()`, `dsi_28nm_pll_save_state()`, `dsi_28nm_pll_restore_state()`, `pll_28nm_register()`, `dsi_pll_28nm_8960_init()`, `dsi_28nm_phy_calibration()`, `dsi_28nm_phy_lane_config()`, `dsi_28nm_phy_enable()`, and `dsi_28nm_phy_disable()`.
- `dsi_phy_28nm_8960_cfgs` supplies `vddio`, PLL ops, PHY ops, VCO range, IO starts, and `has_phy_regulator`.

## Control Flow

PLL set-rate calculates feedback and reference divider fields from the requested VCO rate and writes control registers. The byte divider determines a VCO parent rate by multiplying the requested byte clock by a factor based on bit-clock range, then writes `factor - 1` to the byte divider register. VCO prepare derives the hidden bit-clock divider from the byte divider, writes it to POSTDIV1, enables PLL control, polls ready, and marks `pll_on`.

PHY enable calculates common D-PHY timings, initializes regulator control registers, programs LDO and strength controls, releases PHY controls, updates regulator settings, runs hardware calibration with a busy poll, configures data and clock lanes, toggles BIST controls, and writes timing registers. Disable clears PHY control and flushes writes.

## Dependencies

The file depends on Linux clock-provider and delay APIs, `dsi_phy_28nm_8960.xml.h`, `dsi.xml.h`, the DSI clock binding indices, and common `msm_dsi_phy` fields. It relies on the common driver to map `reg_base`, `base`, and `pll_base`, handle runtime PM and external supply enablement, and expose the registered clocks.

## Integration Points

The common DT match table selects `dsi_phy_28nm_8960_cfgs` for `qcom,dsi-phy-28nm-8960`. The custom clock tree exposes `dsiNpllbyte` and `dsiNpll` to the DSI host. Common PLL save/restore preserves the VCO and divider registers when PHY reset invalidates PLL programming.

## Risks

The byte divider has a custom parent-rate contract; incorrect byte-clock requests can yield wrong hidden bit divider programming. Calibration polling has no explicit error return on timeout. The clock names use `phy->id + 1`, which is intentional for this older block but easy to break if refactored. Static lane/BIST/register sequences are hardware-specific and not lane-mask aware.

## Test/Build Signals

Build coverage requires `CONFIG_DRM_MSM_DSI_28NM_8960_PHY`, the 8960 register XML header, and clock framework support. Runtime signals include byte/pixel clock rates matching requested modes, PLL ready polling success within timeout, calibration completing before lane use, PLL state restore after reset, and stable modesets on both configured IO starts.
