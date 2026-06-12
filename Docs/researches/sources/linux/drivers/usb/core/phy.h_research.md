# Research: sources/linux/drivers/usb/core/phy.h

## Purpose
`phy.h` is the internal USB core declaration header for the roothub generic-PHY wrapper implemented in `phy.c`.

## Important APIs/Data Structures
- Forward declarations for `struct device` and opaque `struct usb_phy_roothub`.
- Allocation APIs: `usb_phy_roothub_alloc()` and `usb_phy_roothub_alloc_usb3_phy()`.
- PHY lifecycle APIs: `usb_phy_roothub_init()`, `usb_phy_roothub_exit()`, `usb_phy_roothub_power_on()`, and `usb_phy_roothub_power_off()`.
- Operational APIs for mode, calibration, connect/disconnect notifications, suspend, and resume.

## Control Flow
This header has no executable control flow. It defines the call surface HCD or core code uses to acquire a roothub PHY handle and apply operations to every PHY associated with that handle.

## Dependencies
- Requires `enum phy_mode` to be visible to consumers that include this header.
- Implementations are in `sources/linux/drivers/usb/core/phy.c`.

## Integration Points
- Included by USB host-controller/core code that needs generic-PHY roothub management.
- Keeps `struct usb_phy_roothub` opaque so callers cannot depend on the list implementation.

## Risks
- Include ordering must provide `enum phy_mode`; this header forward-declares structs only.
- API users must honor the intended lifecycle: allocate, init, set mode/calibrate as needed, power on, then reverse during suspend/remove.

## Test/Build Signals
- Header compile coverage comes from files including it.
- Build failures would usually appear as missing `enum phy_mode` visibility or signature drift from `phy.c`.
