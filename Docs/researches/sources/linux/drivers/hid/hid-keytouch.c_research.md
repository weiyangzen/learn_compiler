# Research: sources/linux/drivers/hid/hid-keytouch.c

## Purpose
This driver replaces the broken report descriptor of the Keytouch IEC keyboard with a fixed boot-keyboard-style descriptor. It exists solely to make a non-compliant device parse and expose sane keyboard input.

## Important APIs/Data Structures
- `keytouch_fixed_rdesc[]` is the replacement HID report descriptor. It describes a keyboard application with modifier bits, reserved padding, LED outputs, and six key array slots.
- `keytouch_report_fixup()` logs the fix, sets `*rsize` to the replacement descriptor size, and returns `keytouch_fixed_rdesc`.
- `keytouch_devices[]` matches `USB_VENDOR_ID_KEYTOUCH` and `USB_DEVICE_ID_KEYTOUCH_IEC`.
- `keytouch_driver` registers only a `.report_fixup` callback.

## Control Flow
When the HID core parses the Keytouch IEC device, it calls `keytouch_report_fixup()`. The original descriptor is ignored unconditionally for the matched device, and the static fixed descriptor is returned to the parser. After that, normal HID core and generic input mapping handle keyboard registration and runtime events.

## Dependencies
- HID report fixup and driver registration APIs from `<linux/hid.h>`.
- Module support from `<linux/module.h>`.
- Keytouch vendor/product IDs from `hid-ids.h`.
- Generic HID keyboard mapping in `hid-input.c` consumes the replacement descriptor.

## Integration Points
- The only integration point is the HID descriptor parsing stage via `.report_fixup`.
- The replacement descriptor includes keyboard LED output usages, so HID input LED handling can drive lock LEDs if the device supports them.
- Userspace receives a standard keyboard input device instead of interacting with the device's malformed descriptor.

## Risks
- The descriptor is replaced unconditionally for the matched product; any hardware revision with a corrected or extended descriptor would lose those capabilities.
- The fixed descriptor is minimal and may omit non-keyboard vendor features if the device actually exposes them.
- Because the static descriptor lives in read-only memory, callers must not attempt to mutate the returned descriptor after fixup.

## Test/Build Signals
- Build success depends on Keytouch IDs in `hid-ids.h`.
- Probe-time `hid_info()` should report that the Keytouch IEC descriptor is being fixed.
- Functional validation is keyboard input registration, ordinary key events, and expected LED behavior through generic HID input.
