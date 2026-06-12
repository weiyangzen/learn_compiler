# Research: sources/linux/drivers/usb/phy/phy-mxs-usb.c

## Purpose
This file implements the Freescale/NXP MXS USB PHY driver for i.MX/MXS/VF610 variants. It handles PHY reset, PLL, power, suspend, wakeup, charger detection, SoC-specific errata flags, and TX calibration properties.

## Important APIs/Data Structures
`struct mxs_phy_data` stores per-compatible flags, and `struct mxs_phy` stores the legacy `usb_phy`, clock, data flags, anatop/SIM regmaps, port ID, TX calibration masks/values, and optional 3.0 V regulator. Important callbacks are `mxs_phy_init()`, `mxs_phy_shutdown()`, `mxs_phy_suspend()`, `mxs_phy_set_wakeup()`, `mxs_phy_on_connect()`, `mxs_phy_on_disconnect()`, and `mxs_phy_charger_detect()`.

## Control Flow
Probe maps registers, gets clock/regmaps/regulator, parses TX calibration DT properties, records the `usbphy` alias, installs PHY callbacks, marks wakeup capable, and registers the PHY. Init delays for clock switching, enables the clock, optionally enables the i.MX7ULP PLL, resets the block, enables the regulator, powers up the PHY, sets auto power/clock bits, applies IP fixes and TX calibration, and disables charger detector interference. Suspend powers down and gates clocks with low-speed exceptions; resume ungates and powers up. Charger detection performs contact, primary, and secondary detection through anatop registers.

## Dependencies
It depends on STMP reset helpers, clocks, MMIO, OF matching, syscon regmaps, regulators, iopoll, and legacy USB PHY APIs.

## Integration Points
It matches multiple `fsl,*-usbphy` compatibles, registers a USB2 PHY, and exposes connect/disconnect/wakeup/charger callbacks to USB controllers. Anatop and SIM phandles integrate with SoC-level analog and low-power wake registers.

## Risks
Behavior is heavily SoC-flag dependent. Some features silently no-op without anatop/SIM regmaps. Charger detection assumes USB1 anatop registers in parts of the flow. Wakeup/disconnect-line workarounds can affect line state timing.

## Test/Build Signals
Build is controlled by `CONFIG_USB_MXS_PHY`. Runtime signals include successful PHY registration, reset/PLL lock, regulator enable, suspend/resume wake behavior, high-speed disconnect detection, and charger type reports.
