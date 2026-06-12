# Research: sources/linux/drivers/platform/x86/samsung-galaxybook.c

## Purpose
This driver supports modern Samsung Galaxy Book ACPI platform features. It handles Samsung-specific ACPI buffer commands, keyboard backlight, charge threshold, platform performance profile, firmware attributes, block-recording privacy state, camera/mic hotkeys, and selected i8042 hotkey filtering.

## Important APIs/Data Structures
`struct samsung_galaxybook` holds platform/ACPI devices, firmware-attribute state, LED/input devices, battery hook, work items, locks, and platform-profile mappings. `struct sawb` is the packed ACPI command/response buffer used with methods `SDLS`, `CSFI`, and `CSXI`. Firmware attributes are modeled by `struct galaxybook_fw_attr` under the `firmware_attributes` class.

## Control Flow
`galaxybook_probe()` obtains the ACPI companion, allocates state, enables the ACPI interface, registers notify handling, enables power-management features, then initializes platform profile, battery threshold extension, keyboard backlight, input device, firmware attributes, and optional i8042 filtering in a specific order. ACPI notifications schedule work for keyboard backlight and block recording, cycle platform profile, emit mic mute/camera switch events, and generate ACPI netlink events.

## Dependencies
The driver depends on ACPI, LED class, input, i8042 filtering, platform profile, power-supply battery hooks, firmware attributes class support, mutex/workqueue helpers, UUID/GUID helpers, and Samsung ACPI IDs `SAM0426` through `SAM0430`.

## Integration Points
Keyboard backlight appears as an LED class device. Charge control is registered as a power-supply extension exposing `charge_control_end_threshold`. Performance modes integrate with `platform_profile`. Firmware attributes expose `power_on_lid_open`, `usb_charging`, and `block_recording` as enumeration attributes. Input reports `KEY_MICMUTE` and `SW_CAMERA_LENS_COVER`.

## Risks
ACPI command validation depends on exact buffer lengths and success/failure marker bytes. Optional features return a positive `GB_NOT_SUPPORTED` sentinel, so callers must distinguish unsupported features from real errors. The platform-profile probe appears to iterate `i = 1` through `buf.iob0`, which assumes the returned performance mode count and `iobs` indexing match firmware layout. Hotkey handling is split between ACPI notify and i8042 filters, so duplicate or missing firmware events can affect user-visible state.

## Test/Build Signals
Build requires the platform x86 firmware-attributes infrastructure plus ACPI, input, LED, platform profile, and power-supply support. Runtime signals include binding to Samsung Galaxy Book ACPI IDs, successful ACPI `SDLS` enable, LED registration, platform-profile choices, firmware-attribute directories, battery extension registration, and correct camera/mic/backlight hotkey behavior.
