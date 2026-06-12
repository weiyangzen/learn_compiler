# Research: sources/linux/include/linux/phy/omap_usb.h

## Purpose
`omap_usb.h` exposes the OMAP USB2 PHY companion hook used to attach a USB comparator/companion to the OMAP USB2 PHY driver.

## Important APIs/Data Structures
- `phy_to_omapusb(x)` converts an embedded `phy` member to `struct omap_usb`.
- `omap_usb2_set_comparator()` registers or sets a `struct phy_companion` for OMAP USB2 when `CONFIG_OMAP_USB2` is enabled.
- The disabled stub returns `-ENODEV`.

## Control Flow
Consumers call `omap_usb2_set_comparator()` with a comparator object. If the OMAP USB2 PHY driver is present, it performs the binding; otherwise the inline stub reports that no device support is available.

## Dependencies
The header depends on `linux/usb/phy_companion.h` and on the OMAP USB2 driver configuration symbols.

## Integration Points
It connects OMAP USB2 PHY code with USB companion/comparator logic used by the USB subsystem on TI platforms.

## Risks
`phy_to_omapusb()` assumes the object embeds a member named `phy`; misuse with another type is unsafe. Disabled builds return `-ENODEV`, so callers must handle optional support without treating it as a fatal platform error unless the hardware requires it.

## Test/Build Signals
Build coverage should include built-in, module, and disabled OMAP USB2 configurations. Runtime signals include successful comparator registration and USB2 PHY role or VBUS detection behavior on OMAP systems.
