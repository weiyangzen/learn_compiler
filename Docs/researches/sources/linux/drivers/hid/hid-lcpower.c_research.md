# Research: sources/linux/drivers/hid/hid-lcpower.c

## Purpose
This driver maps proprietary LC Power RC1000MCE remote-control usages to standard Linux key codes. It is a small input-mapping shim based on the TopSeed-style vendor usage page.

## Important APIs/Data Structures
- `ts_map_key_clear(c)` wraps `hid_map_usage_clear()` for `EV_KEY` mappings.
- `ts_input_mapping()` handles only `HID_UP_LOGIVENDOR` usages.
- Vendor usage mappings include colored keys (`KEY_YELLOW`, `KEY_GREEN`, `KEY_BLUE`, `KEY_RED`) and media/navigation keys (`KEY_HOME`, `KEY_TV`, `KEY_VCR`, `KEY_MENU`).
- `ts_devices[]` matches `USB_VENDOR_ID_LCPOWER` and `USB_DEVICE_ID_LCPOWER_LC1000`.
- `ts_driver` registers the mapping callback.

## Control Flow
During HID input configuration, non-Logitech-vendor usages return `0` and continue through generic mapping. Recognized LC Power vendor usages are mapped to explicit remote-control key codes and return `1`. Unknown usages on the same page return `0`, allowing generic fallback.

## Dependencies
- HID mapping helpers and driver registration from `<linux/hid.h>`.
- Linux input key definitions from the included kernel headers.
- LC Power device IDs from `hid-ids.h`.
- Generic HID input setup invokes the mapping callback and registers the final input device.

## Integration Points
- Integrates through the HID `input_mapping` callback.
- Userspace media-center software sees standard key codes instead of vendor-specific usages.
- Generic HID core handles parsing, start, event dispatch, and module registration.

## Risks
- The mapping assumes the `HID_UP_LOGIVENDOR` usage IDs are specific to this remote under the matched product.
- Unknown usages are allowed to fall through to generic mapping rather than being explicitly ignored, which may expose miscellaneous events if the descriptor has additional vendor bits.
- The driver name includes spaces (`"LC RC1000MCE"`), which is established here but differs from most simple HID driver names.

## Test/Build Signals
- Build success requires the LC Power vendor/product IDs in `hid-ids.h`.
- Runtime validation should confirm the remote's colored and media buttons emit the mapped `KEY_*` values.
- Evdev capability inspection should show these keys after HID input registration.
