# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-aio.c

## Purpose
This module handles WMI hotkey events for Dell All-In-One systems using two known event GUIDs. It translates firmware event payloads into Linux input events for volume, mute, display switching, and brightness keys.

## Important APIs/data structures
`struct dell_wmi_event` models the newer WMI buffer format with length, type, and variable event words. `dell_wmi_aio_keymap` is a sparse keymap containing legacy and extended scancodes. A single global `input_dev` is registered for all events.

## Control flow
Module initialization searches `dell_wmi_aio_guids` with `wmi_has_guid()`. If a GUID exists, it allocates and registers the input device, then installs a WMI notify handler. The notify handler accepts integer objects directly as scancodes or buffer objects either in `dell_wmi_event` format or as broken single-byte buffers. Recognized scancodes are passed to `sparse_keymap_report_event()`. Exit removes the handler for the currently detected GUID and unregisters the input device.

## Dependencies
It depends on the ACPI WMI legacy notify APIs, the input subsystem, and sparse keymap helpers. It is independent of the larger Dell WMI base driver.

## Integration points
The driver publishes `"Dell AIO WMI hotkeys"` on the input subsystem and binds by WMI module aliases for `284A0E6B-380E-472A-921F-E52786257FB4` and `02314822-307C-4F66-BF0E-48AEAEB26CC8`.

## Risks
The global input device and first-matching GUID model assumes only one relevant AIO WMI event source. Buffer validation is minimal by design to support broken firmware, so malformed payloads can be ignored or mapped only from the first byte.

## Test/build signals
Build requires WMI and input sparse-keymap support. Runtime validation is presence of one alias GUID, successful input registration, and key events visible via evdev when AIO hotkeys are pressed.
