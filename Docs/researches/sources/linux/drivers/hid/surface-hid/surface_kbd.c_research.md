# Research: sources/linux/drivers/hid/surface-hid/surface_kbd.c

## Purpose
`surface_kbd.c` implements the legacy SSAM keyboard HID transport used by Surface Laptop 1 and 2. It adapts KBD/TC SSAM commands and events to the shared Surface HID core.

## Important APIs/Data Structures
`enum surface_kbd_cid` defines command IDs for descriptor reads, caps-lock LED control, generic input events, hotkey input events, and feature report retrieval. `KBD_FEATURE_REPORT_SIZE` is the fixed report size for the single supported read-only feature report. The driver fills `surface_hid_device_ops` with keyboard-specific descriptor, output report, feature get, and unsupported feature set callbacks.

## Control Flow
`surface_kbd_probe()` binds to the SSAM controller through `ssam_client_bind()`, allocates `surface_hid_device`, constructs a fixed SSAM UID for the legacy keyboard, configures a broad SAM event notifier, assigns ops, and calls `surface_hid_device_add()`. Descriptor and feature report requests are synchronous SSAM commands with exact response length checks. Event handling manually matches category, target, and instance, accepts generic and hotkey input command IDs, then forwards input data to `hid_input_report()`. Output reports are limited to caps-lock LED updates: the code finds the HID LED field, extracts the caps-lock bit, and sends a SSAM LED command.

## Dependencies
The file depends on platform driver APIs, ACPI matching, HID helpers, unaligned helpers, SSAM controller APIs, and `surface_hid_core.h`.

## Integration Points
It registers a platform driver named `surface_keyboard` with ACPI ID `MSHW0096`. The shared core handles HID registration, descriptor validation, raw request dispatch, notifier registration, and PM callbacks.

## Risks
Only caps-lock LED output reports are supported; other output reports fail with `-EIO`. Feature set is unsupported. Event matching uses `SSAM_EVENT_MASK_NONE` and then filters manually because registry/category do not line up, so mistakes could accept or drop events. The fixed feature report size and fixed UID make this path specific to legacy devices.

## Test/Build Signals
Build requires `CONFIG_SURFACE_KBD` and Surface Aggregator support. Runtime signals include deferred probing when the SSAM controller is not ready, descriptor/feature length protocol errors, caps-lock LED behavior, input and hotkey report delivery, and HID registration on ACPI `MSHW0096` systems.
