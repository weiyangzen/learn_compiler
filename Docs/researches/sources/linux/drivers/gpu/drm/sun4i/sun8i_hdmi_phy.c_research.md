# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_hdmi_phy.c

## Purpose
This file implements the Allwinner HDMI PHY support used by the sun8i DW HDMI wrapper. It initializes PHY resources, programs variant-specific analog/PLL settings, exposes DW HDMI PHY ops or configuration tables, and provides PHY lookup by phandle.

## Important APIs/Data Structures
- H6 MPLL/current/PHY configuration tables are passed to the DW HDMI core for that PHY style.
- A83T PHY ops program the DW HDMI gen2 PHY over its I2C interface.
- H3/A64/R40 PHY ops directly program Allwinner analog and PLL registers, using the optional PHY clock.
- `sun8i_hdmi_phy_init()` and `sun8i_hdmi_phy_deinit()` manage reset, clocks, optional PHY clock creation, and variant init.
- `sun8i_hdmi_phy_set_ops()` fills `dw_hdmi_plat_data` with either custom ops or DW HDMI tables.
- `sun8i_hdmi_phy_get()` resolves a PHY platform device from a DT node.

## Control Flow
Probe allocates PHY state, maps regmap, obtains bus/mod/PLL clocks as required by variant flags, obtains reset, and stores drvdata. DW HDMI bind later gets this PHY, calls init, then hands the PHY ops/tables to DW HDMI. Variant init may unlock scrambled registers, set I2C address, calibrate analog state, enable DDC pins, or configure REXT. Per-mode PHY ops set polarity and program frequency-dependent values.

## Dependencies
The file depends on Linux delay, OF platform lookup, platform driver APIs, regmap, clk/reset resources, and DW HDMI PHY helper APIs.

## Integration Points
It is registered by `sun8i_dw_hdmi.c` module init and consumed through `sun8i_hdmi_phy_get()`. `sun8i_hdmi_phy_clk.c` registers `clk_phy` when `has_phy_clk` is set.

## Risks
Many analog/PLL settings are magic constants from BSP or inferred documentation. H3-family code must preserve PLL parent/divider fields shared with the clock provider. Calibration polling is best-effort. Variant mismatches can break HPD, DDC, or high-frequency modes.

## Test/Build Signals
Build signal is successful registration of `sun8i_hdmi_phy_driver`. Runtime signals include successful PHY phandle resolution, clock/reset enable, HPD/DDC function, stable modes across frequency bands, and clean deinit after DW HDMI unbind.
