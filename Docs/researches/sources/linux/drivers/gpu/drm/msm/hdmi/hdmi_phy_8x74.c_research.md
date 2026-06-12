# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi_phy_8x74.c

## Purpose
Defines the compact power sequence and resource table for 8x74/8084-generation msm HDMI PHY hardware.

## Important APIs and Data Structures
The exported object is `const struct hdmi_phy_cfg msm_hdmi_phy_8x74_cfg`. Local callbacks are `hdmi_phy_8x74_powerup()` and `hdmi_phy_8x74_powerdown()`. Resource names are regulators `core-vdda` and `vddio`, and clocks `iface` and `alt_iface`.

## Control Flow
Powerup writes fixed analog, BIST, pattern, and power-control registers, ending with `REG_HDMI_8x74_PD_CTRL1 = 0x20`. Powerdown writes `0x7f` to `REG_HDMI_8x74_PD_CTRL0`. The pixel clock argument is unused.

## Dependencies
Depends on `hdmi.h` for PHY structures, register definitions, and `hdmi_phy_write()`. The common PHY driver handles matching, regulator acquisition, and clock enablement.

## Integration Points
The common OF table maps both `qcom,hdmi-phy-8974` and `qcom,hdmi-phy-8084` to this config. No PLL init is provided for this type by `hdmi_phy.c`.

## Risks
The sequence is fixed and offers no rate-dependent tuning. Both regulator names and both clock names must match device tree. With no PLL provider in this subset, platform clock integration must be verified outside this file.

## Test and Build Signals
Build requires 8x74 register macros. Runtime checks should confirm successful probe on 8974/8084 compatibles, regulator/clock enablement, stable HDMI output, and correct powerdown without lingering PHY current draw.
