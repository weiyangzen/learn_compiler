# Research: sources/linux/drivers/platform/x86/msi-wmi.c

## Purpose
This legacy MSI WMI driver handles MSI hotkey WMI events and, on systems using vendor backlight control, registers a WMI-backed backlight device.

## Important APIs/Data Structures
The file defines BIOS and event GUIDs, MSI/Wind scancodes, a sparse keymap, `event_wmis[]` for event GUID variants, a backlight map of six firmware levels, and global input/backlight state.

## Control Flow
Init scans supported event GUIDs, creates an input device, installs a WMI notify handler, and records the chosen event variant. If the BIOS GUID exists and ACPI video selects vendor backlight, it registers a platform backlight. Notify validates integer events, maps scancodes, suppresses duplicate GPE storms for the MSI event GUID within 50 ms, and reports keys except brightness keys when ACPI video handles brightness. Backlight get/set query or set WMI blocks.

## Dependencies
It depends on legacy WMI block/query/notify APIs, input sparse-keymap, backlight core, ACPI video backlight detection, and module init/exit.

## Integration Points
Userspace sees `MSI WMI hotkeys` input events and optionally `msi-wmi` backlight. Brightness keys are intentionally filtered when another backlight path is active.

## Risks
The duplicate-event quirk is time based and global. WMI block return type is expected to be integer; type mismatches fail backlight setup. Cleanup assumes `backlight_device_unregister()` is safe for the global pointer state.

## Test/Build Signals
Build signals include WMI aliases for all GUIDs and backlight/input APIs. Runtime tests should verify event GUID selection, duplicate suppression, ignored Wind keys, vendor backlight registration only under `acpi_backlight_vendor`, and WMI block brightness mapping.
