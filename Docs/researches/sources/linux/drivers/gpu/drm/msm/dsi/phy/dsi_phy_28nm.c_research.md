# Research: sources/linux/drivers/gpu/drm/msm/dsi/phy/dsi_phy_28nm.c

## Purpose

This file implements the non-8960 MSM 28 nm DSI PHY and PLL backend. It provides VCO programming for HPM, LP, and 8226-style variants, registers byte/pixel PLL clocks, saves/restores PLL state across PHY resets, and programs 28 nm D-PHY lane/timing/regulator registers.

## Important APIs/Data Structures

- `lpfr_lut[]` maps VCO rates to loop-filter resistance values for PLL setup.
- `struct pll_28nm_cached_state` stores VCO rate, postdividers, and byte mux state.
- `struct dsi_pll_28nm` embeds `clk_hw`, points to the owning `msm_dsi_phy`, and stores cached state.
- PLL functions include `dsi_pll_28nm_clk_set_rate()`, `dsi_pll_28nm_clk_recalc_rate()`, HPM/LP/8226 prepare paths, `dsi_pll_28nm_vco_unprepare()`, `dsi_28nm_pll_save_state()`, `dsi_28nm_pll_restore_state()`, `pll_28nm_register()`, and `dsi_pll_28nm_init()`.
- PHY functions include `dsi_28nm_dphy_set_timing()`, regulator-enable helpers for DCDC/LDO mode, `dsi_28nm_phy_enable()`, and `dsi_28nm_phy_disable()`.
- Exported cfgs cover HPM, HPM family B, LP, 8226, and 8937 variants.

## Control Flow

PLL rate setting chooses integer or fractional mode based on divisibility by the 19.2 MHz reference, configures loop-filter and calibration registers, writes SDM fields, applies quirk-dependent delay, and programs refclk/power/calibration controls. Prepare differs by quirk: HPM retries reset and power sequencing, 8226 uses its own calibration and retry sequence, and LP uses shorter nanosecond delays and a different lock-detect toggle. Clock registration exposes VCO-derived analog postdivider, indirect divide-by-2, pixel PLL divider, byte mux, and fixed byte clock.

PHY enable calculates base D-PHY timings, writes strength, enables internal regulator in LDO or DCDC mode, writes timing controls, programs common PHY controls, initializes data lanes and clock lane, and selects `BITCLK_HS_SEL` according to PHY ID and slave usecase. Disable clears PHY control, disables the internal regulator, and flushes writes.

## Dependencies

The implementation depends on Linux clock framework APIs, divider/mux/fixed-factor registration helpers, delay APIs, DT clock binding indices, `dsi_phy_28nm.xml.h`, `dsi.xml.h`, and the common PHY wrapper from `dsi_phy.c`. The common driver must map `base`, `pll_base`, and `reg_base` and manage the external `vddio` supply.

## Integration Points

The common DT match table selects these cfgs for several 28 nm compatible strings. PLL registration populates `DSI_PIXEL_PLL_CLK` and `DSI_BYTE_PLL_CLK`. The common save/restore hooks reprogram VCO and postdivider/mux state after PHY reset. DSI host usecase selection affects bit clock output routing for dual-DSI operation.

## Risks

PLL sequencing is highly quirk-specific and relies on fixed delays and limited retry counts. `lpfr_lut[]` only covers the declared VCO range; out-of-range requests fail. LDO versus DCDC regulator programming depends on a DT boolean. Static lane programming assumes all data lanes and hard-coded strengths. Incorrect usecase or ID detection can route the bit clock incorrectly.

## Test/Build Signals

Build coverage requires `CONFIG_DRM_MSM_DSI_28NM_PHY`, clock-provider helpers, and 28 nm register definitions. Runtime signals include successful PLL lock on HPM/LP/8226 variants, byte and pixel PLL clocks rounding within 350-750 MHz VCO limits, PLL save/restore across modesets, panel bring-up in LDO and DCDC modes, and clean enable/disable without regulator or PM imbalance.
