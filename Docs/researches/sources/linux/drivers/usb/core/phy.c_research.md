# Research: sources/linux/drivers/usb/core/phy.c

## Purpose
`phy.c` wraps one or more generic PHY objects behind a USB roothub handle. It lets HCD code initialize, set mode, calibrate, notify connect/disconnect, power, suspend, and resume all PHYs associated with a controller in a consistent order.

## Important APIs/Data Structures
- `struct usb_phy_roothub` is both the list head handle and per-PHY list entry containing `struct phy *phy`.
- `usb_phy_roothub_alloc()` discovers all `phys` phandles, preferring a named `usb2-phy` entry when present.
- `usb_phy_roothub_alloc_usb3_phy()` creates a separate handle for a named `usb3-phy` only when a separate `usb2-phy` exists.
- Lifecycle APIs: `usb_phy_roothub_init()`, `usb_phy_roothub_exit()`, `usb_phy_roothub_power_on()`, and `usb_phy_roothub_power_off()`.
- Operational APIs: `usb_phy_roothub_set_mode()`, `usb_phy_roothub_calibrate()`, `usb_phy_roothub_notify_connect()`, `usb_phy_roothub_notify_disconnect()`, `usb_phy_roothub_suspend()`, and `usb_phy_roothub_resume()`.

## Control Flow
Allocation counts `phys` entries and uses devm allocation. Named lookup paths add the named PHY when found; indexed lookup adds every available PHY until `-ENODEV` ends discovery. Init and power-on walk the list forward; on failure they unwind already-initialized or powered PHYs in reverse. Power-off walks reverse order. Suspend powers off PHYs and exits them only when the controller cannot wake the system; resume re-initializes only in that non-wakeup case and then powers on.

## Dependencies
- Generic PHY framework from `linux/phy/phy.h`.
- Device-tree PHY lookup APIs such as `devm_of_phy_get()`, `devm_of_phy_get_by_index()`, and `of_count_phandle_with_args()`.
- Device wakeup policy via `device_may_wakeup()`.
- Public declarations from `"phy.h"`.

## Integration Points
- HCD probe/resume/suspend code can hold a `struct usb_phy_roothub *` and call these wrappers without tracking individual PHYs.
- USB2/USB3 shared-controller setups use the separate USB3 allocation helper to avoid double-using PHYs.

## Risks
- The same structure type is used for the head and entries; callers should treat the handle as opaque.
- Named PHY behavior is policy-sensitive: if `usb2-phy` exists, allocation returns immediately with only that PHY for the primary handle.
- Error unwinding must preserve init/power ordering; adding new operations should mirror the existing reverse cleanup pattern.

## Test/Build Signals
- Most behavior is gated by `CONFIG_GENERIC_PHY`; helpers return success or `NULL` when generic PHY support or DT PHYs are absent.
- Validate with controllers having no PHYs, indexed PHYs, named USB2/USB3 PHYs, failing PHY callbacks, and wakeup-capable suspend/resume.
