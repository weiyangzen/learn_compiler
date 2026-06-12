# Research: sources/linux/include/linux/phy/phy-sun4i-usb.h

## Purpose
`phy-sun4i-usb.h` exposes an Allwinner sun4i USB PHY-specific squelch-detect control helper.

## Important APIs/Data Structures
- `sun4i_usb_phy_set_squelch_detect(struct phy *phy, bool enabled)` enables or disables squelch detection on a sun4i USB PHY.
- The header includes the local generic PHY declaration through `"phy.h"`.

## Control Flow
Consumers with a sun4i USB PHY handle call the helper when USB line-detection behavior needs to change. The implementation programs provider-specific registers.

## Dependencies
It depends on `struct phy` from the generic PHY header and on the sun4i USB PHY driver implementation for the function body.

## Integration Points
This is a vendor-specific extension layered on top of generic PHY handles, integrating Allwinner USB controller behavior with PHY analog signal-detection configuration.

## Risks
The function has no compile-time provider check beyond the `struct phy *` type, so passing a non-sun4i PHY would be a caller bug. Incorrect squelch settings can affect USB attach/detach or low-level signal detection.

## Test/Build Signals
Build signals include Allwinner USB PHY/controller drivers. Runtime signals include USB device detection and reliable operation when squelch detect is toggled.
