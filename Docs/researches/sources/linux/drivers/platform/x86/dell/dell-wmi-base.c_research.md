# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-base.c

## Purpose
This is Dell's main WMI hotkeys driver. It receives Dell event-buffer notifications, combines fixed keymaps with optional DMI-provided scancode tables, reports Linux input events, and coordinates privacy hotkeys and tablet-mode switch reporting.

## Important APIs/data structures
`struct dell_wmi_priv` stores the input device, tablet switch input device, and descriptor interface version. Static `key_entry` tables cover event types `0x0000`, `0x0010`, `0x0011`, and `0x0012`. `struct dell_bios_hotkey_table` and `handle_dmi_entry()` parse SMBIOS type `0xB2` firmware hotkey mappings. `dell_wmi_events_set_enabled()` uses Dell SMBIOS application registration on systems that require it.

## Control flow
`late_initcall(dell_wmi_init)` applies DMI quirks, optionally enables WMI events through SMBIOS, registers the privacy WMI subdriver, then registers a WMI driver for `DELL_EVENT_GUID`. Probe refuses to bind until `dell-wmi-descriptor` has validated the interface and provided the version. Input setup merges DMI scancodes and built-in tables into one sparse keymap. Notify processing walks one or more 16-bit event records, handles version-0 buffer garbage by truncating to the first record, dispatches scancodes by event type, delegates privacy type `0x0012` events to `dell_privacy_process_event()`, and reports remaining keys.

## Dependencies
It depends on `dell-wmi-descriptor`, Dell SMBIOS, `dell-wmi-privacy.h`, DMI walking, input sparse keymap, ACPI video brightness arbitration, and the WMI bus.

## Integration points
It exposes `"Dell WMI hotkeys"` input events, optional `"Dell tablet mode switch"` switch input, calls `dell_laptop_call_notifier()` for keyboard backlight changes, and lets the privacy subdriver handle microphone/camera privacy events.

## Risks
Firmware event buffers vary by interface version and may contain stale data. DMI hotkey tables can contain unknown BIOS keycodes. Brightness keys are deliberately suppressed when ACPI video already handles them to avoid duplicate events.

## Test/build signals
Build requires Dell WMI descriptor exports and optional privacy support. Runtime signals include descriptor validation, input device registration, correct sparse-keymap reporting for hotkeys, and clean event enable/disable on DMI-listed systems.
