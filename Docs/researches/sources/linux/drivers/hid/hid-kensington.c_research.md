# Research: sources/linux/drivers/hid/hid-kensington.c

## Purpose
This driver fixes input mapping for the Kensington Slimblade Trackball by translating two Microsoft-vendor-page usages into Linux mouse buttons. It supplements the generic HID mapper for controls that the default path would otherwise ignore or misclassify.

## Important APIs/Data Structures
- `ks_map_key(c)` wraps `hid_map_usage()` for `EV_KEY` mappings.
- `ks_input_mapping()` handles only usages on `HID_UP_MSVENDOR`.
- Vendor usage `0x01` maps to `BTN_MIDDLE`; vendor usage `0x02` maps to `BTN_SIDE`.
- `ks_devices[]` matches `USB_VENDOR_ID_KENSINGTON` and `USB_DEVICE_ID_KS_SLIMBLADE`.
- `ks_driver` registers the mapping through `.input_mapping`.

## Control Flow
During HID input setup, `ks_input_mapping()` returns `0` for non-Microsoft-vendor usages so generic mapping can continue. For the two known vendor usages, it calls `hid_map_usage()` with the desired button code and returns `1`, indicating that the usage has been fully handled. Unknown Microsoft-vendor usages fall back to generic processing by returning `0`.

## Dependencies
- HID input mapping helpers and usage page constants from `<linux/hid.h>`.
- Linux input button definitions from `<linux/input.h>`.
- Device IDs from `hid-ids.h`.
- Generic HID input setup in `hid-input.c` supplies `hid_input`, `hid_field`, `hid_usage`, and capability bit pointers.

## Integration Points
- Integrates through the HID driver's `input_mapping` callback.
- Userspace sees the trackball's extra controls as normal mouse button events.
- Generic HID core remains responsible for parse/start/remove and for all standard mouse axes/buttons.

## Risks
- The mapping is hard-coded to one product ID; similar Kensington devices with the same vendor usages will not benefit unless added.
- Unknown `HID_UP_MSVENDOR` usages are not suppressed, so generic fallback may still create miscellaneous input controls if a descriptor exposes unexpected 1-bit fields.
- The file assumes the vendor usage meanings are stable for the Slimblade model.

## Test/Build Signals
- Build success requires the Kensington Slimblade IDs in `hid-ids.h`.
- Runtime validation should inspect evdev capabilities and confirm `BTN_MIDDLE` and `BTN_SIDE` appear and fire for the expected physical controls.
- No separate probe log is emitted; successful binding and input registration are the main signals.
