# Research: sources/linux/drivers/phy/ti/phy-da8xx-usb.c

## Purpose
This file implements the TI DA8xx USB PHY driver. It exposes separate USB 1.1 and USB 2.0 generic PHY instances, controls CFGCHIP register bits through a regmap, manages the PHY clocks, and supports both device-tree and legacy lookup based consumers.

## Important APIs and Data Structures
`struct da8xx_usb_phy` stores the device, provider, two PHY objects, two 48 MHz clocks, and CFGCHIP regmap. `da8xx_usb11_phy_ops` handles USB 1.1 power; `da8xx_usb20_phy_ops` handles USB 2.0 power and `set_mode`. `da8xx_usb_phy_of_xlate()` maps OF argument `0` to USB2.0 and `1` to USB1.1. Runtime PM callbacks program global PHY power-down and PLL bits.

## Control Flow
Probe allocates state, obtains CFGCHIP either from platform data or `ti,da830-cfgchip`, gets `usb1_clk48` and `usb0_clk48`, creates both PHYs, assigns drvdata, and registers an OF provider or legacy lookups for `ohci-da8xx` and `musb-da8xx`. It enables initial session-end and VBUS detection bits, marks runtime PM active, enables managed PM, and forbids runtime PM by default. USB1.1 power-on enables its clock, clears suspend, and takes a runtime PM reference to keep USB2.0-related PHY power alive. USB2.0 power-on enables its clock and clears OTG powerdown; mode selection writes forced host/device/no-override OTG mode bits.

## Dependencies
The driver uses the generic PHY framework, runtime PM, common clock framework, Linux regmap, TI DA8xx CFGCHIP bit definitions, syscon lookup, OF matching, and optional legacy platform data.

## Integration Points
USB controller drivers consume either OF PHYs or the legacy `phy_create_lookup()` aliases. The USB 2.0 PHY's `.set_mode` integrates with host, peripheral, and OTG role selection. CFGCHIP is shared SoC control state, so this driver coordinates USB PHY power with other DA8xx platform components.

## Risks
USB1.1 depends on a runtime PM reference to prevent USB2.0 output-clock related shutdown; imbalance would affect power management. Legacy and OF paths have different lookup mechanisms. Runtime PM is enabled but forbidden by default, so users expecting automatic autosuspend need to opt in through sysfs. Failed `pm_runtime_get_sync()` in USB1.1 power-on is not checked after clock and register writes.

## Test and Build Signals
Build signals are successful compilation with DA8xx PHY support and no missing CFGCHIP definitions. Probe-time logs identify missing syscon, clocks, PHY creation, or provider registration. Runtime validation includes USB1.1 OHCI and USB2.0 MUSB consumers acquiring the intended PHY, USB2.0 role changes updating OTGMODE, and runtime resume polling `CFGCHIP2_PHYCLKGD` successfully.
