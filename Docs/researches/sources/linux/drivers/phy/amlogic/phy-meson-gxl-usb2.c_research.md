# Research: sources/linux/drivers/phy/amlogic/phy-meson-gxl-usb2.c

## Purpose
This driver controls the Meson GXL/GXM USB2 PHY, including reset, clock enable, OTG/device/host pull-down settings, and PHY power reset state.

## Important APIs/Data Structures
`struct phy_meson_gxl_usb2_priv` contains the MMIO regmap, current `enum phy_mode`, enabled flag, optional clock, and optional shared reset. `phy_meson_gxl_usb2_ops` implements init, exit, power on/off, set mode, and reset. Registers `U2P_R0..R3` cover UTMI/OTG controls, pull-downs, ID pullup, reference clock selection, and reset.

## Control Flow
Probe maps the register resource, defaults the mode to `PHY_MODE_USB_HOST`, initializes the regmap, gets optional `phy` clock and shared reset, creates the PHY, and registers a simple provider. Init resets the PHY and prepares the clock. Set-mode programs DM/DP pull-down and ID pull-up for host/OTG or device, then resets the PHY if it is currently enabled. Power-on clears `POWER_ON_RESET`, marks enabled, and re-applies the current mode. Power-off marks disabled and asserts `POWER_ON_RESET`. Exit disables the clock and rearms reset.

## Dependencies
The driver uses generic PHY, regmap MMIO, optional clocks, optional shared resets, and PHY mode enums.

## Integration Points
The compatible string is `amlogic,meson-gxl-usb2-phy`. USB controller or role-switch code can call `.set_mode` to move between host, OTG, and device behavior.

## Risks
The initial host mode may be wrong for boards that expect device mode before consumers set it. Reset is conditional on `is_enabled`, so set-mode before power-on only stores state. Optional shared reset behavior means hardware reset sequencing can differ between boards.

## Test/Build Signals
Build signal is successful Amlogic PHY compilation. Runtime signals are correct USB role behavior, stable reset after mode changes, and no clock/reset errors during init and exit.
