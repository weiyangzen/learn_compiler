# Research: sources/linux/drivers/gpu/drm/msm/dsi/phy/dsi_phy_14nm.c

## Purpose

This file implements the MSM 14 nm DSI PHY and PLL backend. It provides PLL fractional/SSC programming, custom N1/N2 post-divider clocks, bonded master/slave synchronization, PLL state save/restore, and v2 D-PHY lane/timing register setup for several 14 nm SoC variants.

## Important APIs/Data Structures

- `struct dsi_pll_config` contains PLL lock, SSC, DEC/FRAC, VCO-count, and KVCO-count parameters.
- `struct dsi_pll_14nm` embeds `clk_hw`, owns a post-divider spinlock, stores cached divider state, and points to a bonded slave PLL.
- `struct dsi_pll_14nm_postdiv` implements custom N1/N2 divider clocks that can mirror divider writes to a slave PHY.
- `pll_14nm_list[]` provides cross-PHY lookup for bonded DSI.
- Key functions include `dsi_pll_14nm_vco_set_rate()`, `dsi_pll_14nm_vco_prepare()`, `dsi_pll_14nm_postdiv_set_rate()`, `dsi_14nm_pll_save_state()`, `dsi_14nm_pll_restore_state()`, `dsi_14nm_set_usecase()`, `pll_14nm_register()`, `dsi_pll_14nm_init()`, `dsi_14nm_dphy_set_timing()`, `dsi_14nm_phy_enable()`, and `dsi_14nm_phy_disable()`.
- Exported cfgs cover generic 14 nm plus 660, 8953, 2290, and 6150 variants with different regulator loads and IO starts.

## Control Flow

PLL rate setting initializes default SSC settings, derives DEC/FRAC values and VCO calibration counts, optionally calculates SSC, commits the slave first when the local PHY is master, then writes local PLL DB registers. VCO prepare writes VREF and starts the PLL through the common PHY block, polling for both lock and ready status. Custom post-divider rate changes update `REG_DSI_14nm_PHY_CMN_CLK_CFG0` under a spinlock and mirror the value to the slave when in master usecase.

PHY enable calculates v2 D-PHY timings, sets common LDO/global test registers, programs all four data lanes plus the clock lane through `lane_base`, resets the digital block, selects bit clock behavior based on ID/usecase, configures PLL usecase, and releases powerdown for PLL and lanes. Disable clears global test and common control registers and flushes writes.

## Dependencies

The file depends on Linux clock framework helpers, divider helpers, spinlocks, delay APIs, 14 nm DSI register XML definitions, DT clock binding indices, and common `msm_dsi_phy` state. The common driver must provide `base`, `pll_base`, `lane_base`, regulator handling, usecase selection, and clock-provider storage.

## Integration Points

`dsi_phy.c` binds these cfgs for multiple 14 nm compatible strings. The registered VCO, N1 postdivider, fixed byte divider, and N2 pixel divider populate DSI byte and pixel PLL clocks. The DSI host selects standalone/master/slave usecases via `msm_dsi_phy_set_usecase()`, which changes PLL buffer and divider propagation behavior during enable/rate changes.

## Risks

Bonded mode depends on global `pll_14nm_list[]` ordering and both PHYs being initialized. SSC is enabled by default with hard-coded parameters and no DT customization in this file. The lane enable path programs all lanes, not a dynamic lane mask. Post-divider mirroring writes the slave common register directly; incorrect usecase setup can desynchronize clocks. Hardware lock polling and reset delays are timing-sensitive.

## Test/Build Signals

Build coverage needs `CONFIG_DRM_MSM_DSI_14NM_PHY`, 14 nm register definitions, and clock divider APIs. Runtime signals include successful PLL lock/ready polling, byte and pixel clock rate propagation through N1/N2 dividers, save/restore preserving VCO and divider state, stable single and bonded DSI modesets, and no regulator or runtime-PM failures across the variant cfgs.
