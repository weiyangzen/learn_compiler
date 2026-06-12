# Research: sources/linux/drivers/hid/hid-generic.c

## Purpose
`hid-generic.c` is the fallback HID driver for devices that do not require or should not use a specialized HID driver. It parses descriptors, starts the default HID connections, and avoids binding when another registered HID driver claims the device.

## Important APIs/data structures
The key callbacks are `hid_generic_match()`, `hid_generic_probe()`, and `hid_generic_reset_resume()`. `__check_hid_generic()` scans other HID drivers with `bus_for_each_drv()` and `hid_match_device()`. The ID table uses a catch-all `HID_DEVICE(HID_BUS_ANY, HID_GROUP_ANY, HID_ANY_ID, HID_ANY_ID)`.

## Control flow
During matching, the driver binds if explicitly told to ignore special drivers, if `HID_QUIRK_IGNORE_SPECIAL_DRIVER` is present, or if no other HID driver matches. It refuses binding when `HID_QUIRK_HAVE_SPECIAL_DRIVER` is set or another driver matches. Probe sets `HID_QUIRK_INPUT_PER_APP`, parses the descriptor, and starts hardware with `HID_CONNECT_DEFAULT`. Reset-resume calls `hidinput_reset_resume()` when the HID input layer claimed the device.

## Dependencies
The file depends on the HID bus and core matching APIs, module support, and the input reset-resume helper. It is intentionally independent of vendor-specific ID definitions.

## Integration points
It registers as `hid-generic` via `module_hid_driver()`. Because its ID table matches everything, its `.match` callback is the main policy gate between generic handling and special HID drivers.

## Risks
Generic matching depends on the current set of registered HID drivers and quirks; ordering or quirk mistakes can make generic bind too early or not at all. The `HID_QUIRK_INPUT_PER_APP` behavior changes input-device splitting for all generic devices. Resume only handles input reset, so non-input generic users depend on lower layers.

## Test/build signals
Build coverage comes from the generic HID driver. Runtime validation includes confirming a device without a special driver binds to `hid-generic`, while one with a matching special driver does not unless `HID_QUIRK_IGNORE_SPECIAL_DRIVER` or the caller's ignore flag applies. Suspend/resume tests should check input state restoration.
