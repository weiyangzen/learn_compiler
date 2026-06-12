# Research: sources/linux/drivers/phy/ti/phy-omap-usb2.c

## Purpose
This file implements the TI OMAP/AM/DRA USB2 PHY driver. It provides a generic PHY, registers a legacy `usb_phy`, manages wakeup/reference clocks, controls PHY power through syscon or the OMAP control-module helper, and applies SoC-specific USB2 errata workarounds.

## Important APIs and Data Structures
`struct omap_usb` stores the legacy `usb_phy`, optional comparator, MMIO base, control device, clocks, feature flags, syscon power fields, and power bit values. `struct usb_phy_data` supplies compatible-specific labels, flags, masks, and on/off values. `omap_usb2_set_comparator()` lets companion drivers provide VBUS and SRP callbacks. Generic `phy_ops` implement init, exit, power_on, and power_off.

## Control Flow
Probe selects compatible data, allocates `omap_usb` and `usb_otg`, maps the PHY base, enables AM654 SR1.0 charger-detect erratum flags if needed, obtains either `syscon-phy-power` and offset or a legacy `ctrl-module` device, gets wakeup and optional reference clocks with old-name fallbacks, sets OTG callbacks according to flags, enables runtime PM, creates the generic PHY/provider, powers the PHY off initially, and registers the legacy USB PHY. Init enables clocks and applies false-disconnect or charger-detect register workarounds. Exit disables clocks. Power on/off updates syscon bits or calls `omap_control_phy_power()`.

## Dependencies
The driver depends on generic PHY, legacy USB PHY/OTG APIs, OMAP control PHY exports, syscon/regmap, clock framework, runtime PM, OF platform helpers, and SoC revision matching through `soc_device_match()`.

## Integration Points
Generic PHY consumers use the OF provider. Legacy USB consumers use `usb_add_phy_dev()`. Companion comparator drivers call `omap_usb2_set_comparator()` to provide `set_vbus` and `start_srp`. Older DTs integrate through `ctrl-module`; newer DTs integrate through `syscon-phy-power`.

## Risks
The global `usb_get_phy(USB_PHY_TYPE_USB2)` in `omap_usb2_set_comparator()` assumes the intended USB2 PHY is discoverable and unique. Old clock-name fallbacks keep compatibility but can hide stale DTs. Probe paths using `of_find_device_by_node()` must balance device references, handled by managed actions. `usb_add_phy_dev()` return is not checked. Errata handling is SoC-revision-sensitive and may be hard to exercise in generic builds.

## Test and Build Signals
Build coverage requires generic PHY, USB PHY, syscon, and OMAP control support. Probe logs show missing control phandles, clocks, or syscon offsets. Runtime validation includes successful clock enable/disable, USB host/device enumeration, comparator VBUS/SRP callback behavior, power-bit transitions, and AM654 SR1.0 charger-detect disable when applicable.
