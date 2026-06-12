# Research: sources/linux/drivers/phy/freescale/phy-fsl-samsung-hdmi.c

## Purpose
This driver programs the Samsung-derived HDMI PHY used on NXP i.MX8MP and exposes the PHY output pixel clock as a clock provider. It chooses PLL settings for requested pixel rates, writes PHY register tables, waits for PLL lock, and restores the programmed rate after runtime PM resume.

## Important APIs/Data Structures
`struct phy_config` stores a pixel clock and seven PLL divider register bytes. `phy_pll_cfg[]` is the fractional-divider lookup table, while `calculated_phy_pll_cfg` stores integer-divider results. `struct reg_settings` describes common register writes. `struct fsl_samsung_hdmi_phy` owns registers, APB/reference clocks, clock hardware, and current config. `phy_clk_ops` implements recalc, determine_rate, and set_rate.

## Control Flow
Probe maps MMIO, enables the APB clock, gets the reference clock, enables runtime PM, registers a clock named `hdmi_pclk`, and publishes it with `of_clk_add_hw_provider()`. Rate determination calls `fsl_samsung_hdmi_phy_find_settings()`, which rejects rates outside 22.25-297 MHz, compares table settings with a calculated integer PMS tuple, and returns the nearest setting. Set-rate calls `fsl_samsung_hdmi_phy_configure()`, which writes common PHY settings, PLL divider registers, S fields, lock-detector parameters, sets mode done, and polls for PLL lock. Runtime suspend disables APB; resume re-enables APB and reconfigures the last selected rate.

## Dependencies
The driver depends on the Linux clock framework, runtime PM, MMIO byte accesses, bitfield helpers, polling helpers, and OF clock provider APIs. Its compatible string is `fsl,imx8mp-hdmi-phy`.

## Integration Points
The HDMI controller consumes the registered `hdmi_pclk` and drives rate changes through normal clock APIs. Device tree supplies `apb` and `ref` clocks and the MMIO resource. Consumers do not use Generic PHY APIs in this file; the integration is clock-provider centric.

## Risks
The integer PMS search uses a global mutable `calculated_phy_pll_cfg`, so concurrent rate calculations would share state, though clock framework serialization may avoid practical races. `fsl_samsung_hdmi_phy_lookup_rate()` assumes the table search leaves `i` valid; out-of-range low rates are filtered before use. A debug log in the fractional-divider fallback references `phy->cur_cfg->pixclk`, which can be null before first configuration. Remove deletes the clock provider but runtime PM disable is not explicit in the remove path.

## Test/Build Signals
Build signals include clock-provider and runtime PM support. Runtime checks are successful `hdmi_pclk` registration, accepted requested rates, no "pixclock too large" errors, no "PLL failed to lock" errors, and correct reprogramming after runtime suspend/resume.
