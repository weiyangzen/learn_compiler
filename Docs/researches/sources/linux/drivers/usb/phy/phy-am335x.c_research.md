# Research: sources/linux/drivers/usb/phy/phy-am335x.c

## Purpose
This file implements the AM335x USB PHY driver. It wraps the generic NOP PHY helper while delegating AM335x-specific power and wakeup register programming to the companion control-module driver.

## Important APIs/Data Structures
`struct am335x_phy` embeds `struct usb_phy_generic`, stores a `struct phy_control *`, a PHY alias ID, and the parsed DR mode. Important callbacks are `am335x_init()`, `am335x_shutdown()`, `am335x_phy_suspend()`, and `am335x_phy_resume()`.

## Control Flow
Probe allocates state, gets the control-module object through `am335x_get_phy_control()`, reads the `phy` alias ID, parses DR mode by PHY node, creates a generic PHY object, overrides init/shutdown, disables wakeup by default, powers the PHY off, and registers the USB PHY. Init powers the chosen PHY on; shutdown powers it off. Suspend optionally enables PHY wakeup, then powers down. Resume powers back on and disables wakeup if it was enabled.

## Dependencies
It depends on OF aliases, USB OF DR-mode parsing, `phy-am335x-control.h`, generic NOP PHY helpers, clock/regulator support through the generic helper, and legacy `usb_phy` registration.

## Integration Points
It binds to `ti,am335x-usb-phy`, registers a USB2 PHY, and uses the hidden `AM335X_CONTROL_USB` driver selected by Kconfig. Its generic PHY object supplies OTG host/peripheral callbacks from `phy-generic.c`.

## Risks
Missing control-module phandle causes probe deferral. Missing aliases are fatal because the control registers are indexed by ID. Wakeup is deliberately disabled by default to avoid immediate DS0 wakeups, so platform policy must explicitly enable it when desired.

## Test/Build Signals
Build is controlled by `CONFIG_AM335X_PHY_USB`, which selects `USB_PHY`, `USB_COMMON`, and `AM335X_CONTROL_USB`. Runtime signals include successful phandle resolution, USB PHY registration, and correct power/wakeup transitions during init and PM.
