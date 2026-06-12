# Research: sources/linux/drivers/usb/phy/of.c

## Purpose
This file provides a small device-tree helper for legacy USB PHY code. It reads the `phy_type` property and returns the corresponding `enum usb_phy_interface`.

## Important APIs/Data Structures
The key data structure is the local `usbphy_modes[]` string table indexed by `USBPHY_INTERFACE_MODE_*` values. The exported API is `of_usb_get_phy_mode(struct device_node *np)`.

## Control Flow
`of_usb_get_phy_mode()` reads `phy_type`; missing or unreadable properties return `USBPHY_INTERFACE_MODE_UNKNOWN`. Otherwise it linearly compares the string against known modes (`utmi`, `utmi_wide`, `ulpi`, `serial`, `hsic`) and returns the matching enum index, falling back to unknown.

## Dependencies
It depends on OF property APIs, USB OF declarations, and USB OTG interface enums. It is compiled when `CONFIG_OF` is enabled.

## Integration Points
The helper is exported with `EXPORT_SYMBOL_GPL`, making it available to USB controller and PHY drivers that parse legacy `phy_type` device-tree properties. It complements other USB OF helpers such as DR mode parsing.

## Risks
The enum-to-string table relies on enum values being valid array indexes. Unknown or misspelled DT strings silently produce `USBPHY_INTERFACE_MODE_UNKNOWN`, so callers must handle fallback behavior.

## Test/Build Signals
Build signal is `CONFIG_OF=y` or `m` including `of.o`. Runtime validation is DT parsing in drivers: valid `phy_type` values produce expected interface modes, and absent properties leave drivers in their default mode.
