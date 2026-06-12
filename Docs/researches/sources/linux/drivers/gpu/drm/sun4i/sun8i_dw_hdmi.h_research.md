# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_dw_hdmi.h

## Purpose
This header defines Allwinner sun8i HDMI PHY registers, PHY/HDMI state structures, quirk structures, and cross-file APIs shared by the DW HDMI wrapper, PHY driver, and PHY clock provider.

## Important APIs/Data Structures
- Register macros cover PHY debug, REXT, unlock, analog, PLL, status, and CEC registers.
- `struct sun8i_hdmi_phy_variant` describes PHY clock support, second PLL availability, DW HDMI MPLL/current/PHY tables, PHY ops, and initialization callback.
- `struct sun8i_hdmi_phy` stores clocks, regmap, reset, calibration, device, and variant data.
- `struct sun8i_dw_hdmi_quirks` and `struct sun8i_dw_hdmi` hold wrapper-level mode and resource state.
- Public helpers include PHY get/init/deinit/set-ops and `sun8i_phy_clk_create()`.

## Control Flow
The header has no executable flow. It defines the state and register contracts used by `sun8i_dw_hdmi.c`, `sun8i_hdmi_phy.c`, and `sun8i_hdmi_phy_clk.c`.

## Dependencies
It depends on DW HDMI bridge declarations, DRM encoder types, Linux clk, regmap, regulator, and reset APIs.

## Integration Points
The DW HDMI wrapper includes this header to interact with the PHY driver. The PHY driver uses the register macros and exports `sun8i_hdmi_phy_driver`; the PHY clock implementation uses the PLL register fields.

## Risks
The register macro surface is broad and hardware-specific. Incorrect masks can corrupt PLL parent/divider fields that the clock provider and PHY configuration both touch.

## Test/Build Signals
Build signal is successful compilation of the three sun8i HDMI translation units. Runtime coverage is observed through PHY initialization, clock registration, DW HDMI mode programming, and HPD/DDC behavior.
