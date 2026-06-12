# Research: sources/linux/drivers/hid/hid-petalynx.c

## Purpose

This driver handles the Petalynx Maxter Remote, correcting a too-low consumer-page maximum in its report descriptor and mapping vendor/consumer usages to remote-control style Linux keys.

## Important APIs and Data Structures

The driver provides `pl_report_fixup()`, `pl_input_mapping()`, and `pl_probe()` in a `struct hid_driver`. `pl_report_fixup()` edits descriptor bytes when the known Maxter pattern is detected. `pl_map_key_clear()` wraps `hid_map_usage_clear()` for EV_KEY mappings. `pl_probe()` sets `HID_QUIRK_NOGET` before parsing and starting the device.

## Control Flow

At probe, the driver marks the device with `HID_QUIRK_NOGET`, parses the descriptor, and starts HID with `HID_CONNECT_DEFAULT`. During descriptor fixup it expands the consumer-page maximum from `0xf9` to `0xfa` at two descriptor positions. During input mapping it handles Logitech vendor-page usages for text and colored keys and consumer-page usages for next/back, returning 1 for handled mappings and 0 otherwise.

## Dependencies

The file depends on HID core, module/device support, Linux input key codes, and ids from `hid-ids.h`. It does not allocate private state or create auxiliary devices.

## Integration Points

The driver binds only the Petalynx Maxter Remote. It integrates with generic HID after applying descriptor fixup and usage mapping. The mapped keys are visible through the normal input subsystem as `KEY_TEXT`, `KEY_RED`, `KEY_GREEN`, `KEY_YELLOW`, `KEY_BLUE`, `KEY_NEXT`, and `KEY_BACK`.

## Risks

Both descriptor repair and usage mapping are highly device-specific. The descriptor fixup depends on exact offsets. The `HID_QUIRK_NOGET` quirk avoids problematic GET_REPORT behavior but could hide feature-report interactions if the device later needs them.

## Test and Build Signals

Expected runtime signals are the descriptor fixup log, successful HID parse/start, and correct input events for colored and navigation keys on the remote. Build coverage is normal HID driver compilation with Petalynx ids available.
