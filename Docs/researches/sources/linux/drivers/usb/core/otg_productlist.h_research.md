# Research: sources/linux/drivers/usb/core/otg_productlist.h

## Purpose
`otg_productlist.h` defines the targeted peripheral list for OTG and embedded hosts, plus a local matcher used to decide whether an attached USB device is supported by that target list.

## Important APIs/Data Structures
- `productlist_table[]` is a static `struct usb_device_id` table with optional entries gated by printer, CDC Ethernet, and USB test configuration.
- `is_targeted(struct usb_device *dev)` checks fixed OTG test-device exceptions and then manually matches the device descriptor against the table.

## Control Flow
`is_targeted()` rejects the OTG HNP test device, accepts the OTG PET device, then walks `productlist_table`. For each entry it applies the same major match flags used by USB device matching: vendor, product, device revision range, class, subclass, and protocol. If no entry matches, it logs an unsupported-device error and returns false.

## Dependencies
- USB matching macros and `struct usb_device_id`.
- Descriptor values in `struct usb_device`.
- Kconfig symbols determine optional table entries: `CONFIG_USB_PRINTER`, `CONFIG_USB_NET_CDCETHER`, and `CONFIG_USB_TEST`.

## Integration Points
- Included by OTG/embedded-host code that needs a target-list policy before full interface caches are available.
- The manual matcher exists because `usb_match_id()` is not usable at this early stage.

## Risks
- The table is product-policy code, not a comprehensive USB compatibility list; platforms are expected to customize it.
- Manual matching can diverge from central USB matching behavior if new match flags are introduced elsewhere.
- Unsupported devices are logged as errors, which is intentional policy feedback but can be noisy during exploratory testing.

## Test/Build Signals
- Header-only code is compiled only by includers.
- Validate with devices matching class-only entries, VID/PID entries, OTG exception VID/PIDs, and builds with optional Kconfig entries enabled/disabled.
