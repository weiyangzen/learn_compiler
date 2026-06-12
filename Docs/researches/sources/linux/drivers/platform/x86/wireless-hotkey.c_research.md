# Research: sources/linux/drivers/platform/x86/wireless-hotkey.c

## Purpose
Implements a simple ACPI platform driver that converts wireless/airplane-mode ACPI notifications into `KEY_RFKILL` input events for AMD, HP, Xiaomi, and LG-compatible devices.

## Important APIs/Data Structures
Defines `struct wl_button` with an input device and physical path buffer, ACPI IDs `HPQ6001`, `WSTADEF`, `AMDI0051`, and `LGEX0815`, `wireless_input_setup()`, `wl_notify()`, and a `platform_driver` with an ACPI match table.

## Control Flow
On probe, the driver allocates state, creates and registers an input device named "Wireless hotkeys", and installs an ACPI device notify handler. Notify event `0x80` emits a press and release of `KEY_RFKILL`; other events are logged. Remove unregisters the ACPI handler and destroys the input device.

## Dependencies
Depends on ACPI companion devices, platform driver matching, and the input subsystem.

## Integration Points
The module aliases allow ACPI modalias binding for the supported HIDs. It exposes a standard rfkill key event rather than directly toggling radios.

## Risks
Only event `0x80` is handled, so firmware variants using other event codes will log but not report input. The driver manually allocates/free state instead of fully devm-managed state, making probe error cleanup important.

## Test/Build Signals
Build with ACPI and input support. Runtime signals include platform binding through ACPI HID, registered "Wireless hotkeys" input device, and `KEY_RFKILL` events when the airplane-mode button is pressed.
