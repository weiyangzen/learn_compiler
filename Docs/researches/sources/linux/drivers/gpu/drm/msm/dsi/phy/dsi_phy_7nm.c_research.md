# Research: sources/linux/drivers/gpu/drm/msm/dsi/phy/dsi_phy_7nm.c

## Purpose

This file implements the modern MSM DSI PHY/PLL backend used by 7 nm and reused for later 5 nm, 4 nm, and 3 nm compatible variants. It provides high-rate PLL programming, bonded master/slave behavior, D-PHY and C-PHY timing support, quirk-specific analog tuning, continuous clock control, and a large set of SoC cfgs.

## Important APIs/Data Structures

- `struct dsi_pll_config` carries VCO, DEC/FRAC, SSC, output divider, and mux configuration.
- `struct pll_7nm_cached_state` stores VCO rate, bit-clock divider, pixel-clock divider, and PLL mux state.
- `struct dsi_pll_7nm` embeds `clk_hw`, owns a PHY pointer, cached state, and optional slave pointer.
- `pll_7nm_list[]` provides cross-PHY lookup for bonded DSI.
- PLL functions include `dsi_pll_7nm_vco_set_rate()`, `dsi_pll_7nm_vco_prepare()`, `dsi_pll_7nm_vco_recalc_rate()`, `dsi_7nm_pll_save_state()`, `dsi_7nm_pll_restore_state()`, `dsi_7nm_set_usecase()`, `pll_7nm_register()`, and `dsi_pll_7nm_init()`.
- PHY functions include `dsi_phy_hw_v4_0_is_pll_on()`, `dsi_phy_hw_v4_0_config_lpcdrx()`, `dsi_phy_hw_v4_0_lane_settings()`, `dsi_7nm_phy_enable()`, `dsi_7nm_set_continuous_clock()`, and `dsi_7nm_phy_disable()`.
- Exported cfgs cover 7 nm, 6375, 8150, 7280, 5 nm 8350/8450/8775p/sar2130p, 4 nm 8550/8650, and 3 nm 8750/kaanapali variants.

## Control Flow

PLL set-rate calculates DEC/FRAC and SSC, writes frequency-independent registers, commits PLL settings, and mirrors programming to the slave when in master usecase. Prepare enables bias and global clocks, resets digital paths, polls lock, enables outputs, and updates `pll_on`; unprepare disables output/global/bias paths. Save/restore preserves VCO and divider/mux registers for recovery after PHY reset.

PHY enable chooses C-PHY or D-PHY v4 timing calculation based on `phy->cphy_mode`, warns if PLL is already on, optionally requests REFGEN through a quirk-controlled spare register, polls REFGEN ready, selects analog strength/rescode/LDO values by quirk, rate, and C-PHY mode, deasserts powerdown, configures lane swap and global controls, releases blocks, sets lane control, configures PLL usecase, writes timing registers in C-PHY or D-PHY layout, and applies lane settings. Disable turns off CDRX, removes REFGEN vote for newer quirks, disables lanes, powers down the common block, and flushes writes. Continuous clock toggles bits in `LANE_CTRL1` and returns whether the caller must clear host-side HS request selection.

## Dependencies

The implementation depends on Linux clock-provider, delay, polling, and register APIs; DSI v4 register XML definitions; common DSI PHY state and timing calculators; and the DSI clock binding indices. The common driver supplies mapped common, PLL, and lane bases and handles supplies/runtime PM.

## Integration Points

`dsi_phy.c` maps many compatible strings to the cfg objects in this file. The PLL clock tree populates DSI byte and pixel PLL clocks for host consumers. DSI host code controls C-PHY mode through the DT `phy-type`, usecase through common helpers, and continuous clock through `msm_dsi_phy_set_continuous_clock()`. Later-node compatibles share this implementation via quirk bits and regulator-load tables.

## Risks

The file has a large quirk matrix, so adding or changing a compatible can alter analog values, REFGEN voting, max-rate limits, and C-PHY behavior. Several comments mark incomplete C-PHY or lane-swap handling. Bonded operation depends on both PHY entries in `pll_7nm_list[]`. On 32-bit builds max PLL rate is clamped to `ULONG_MAX`, so very high rates require extra care. PLL and REFGEN polling are hardware-timing sensitive.

## Test/Build Signals

Build coverage requires `CONFIG_DRM_MSM_DSI_7NM_PHY`, 64-bit and 32-bit compile paths for rate limits, and all exported cfg names referenced by the common match table. Runtime validation should cover D-PHY and C-PHY modes, low and high bit-clock thresholds, each quirk family, REFGEN vote/unvote paths, continuous clock toggling, bonded master/slave PLL mirroring, PLL save/restore, and modeset enable/disable without PLL-on warnings.
