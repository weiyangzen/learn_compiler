# Research: sources/linux/drivers/platform/x86/lenovo/wmi-hotkey-utilities.c

## Purpose
This driver exposes Lenovo Super Hotkey Utility WMI mute LEDs as Linux LED class devices for mic mute and audio mute.

## Important APIs/Data Structures
`struct lenovo_super_hotkey_wmi_private` stores two `led_classdev` objects and the WMI device. `struct wmi_led_args` is the SetFeature input payload. LED type enums distinguish mic and audio mute. WMI method IDs query support and set LED state through GUID `CE6C0974-0407-4F50-88BA-4FC3B6559AD8`.

## Control Flow
Probe allocates private data and initializes both LED types. Each LED init queries support with `WMI_LUD_GET_SUPPORT`; if the returned version matches the expected support version, it registers a managed LED class device with the appropriate default audio trigger. Brightness writes call `WMI_LUD_SET_FEATURE` with on/off feature IDs.

## Dependencies
It depends on WMI method evaluation, ACPI integer returns, LED class devices, and devm resource management.

## Integration Points
The LED names are `platform::micmute` and `platform::mute`, with default triggers `audio-micmute` and `audio-mute`. Userspace and audio subsystems can drive the LEDs through the LED class.

## Risks
Support checks are strict version comparisons; unknown but compatible firmware versions are ignored with warnings. The driver does not track hardware brightness state; it only implements blocking set callbacks.

## Test/Build Signals
Build signals include LED and WMI subsystem availability. Runtime tests should verify support query responses, LED class registration, default trigger binding, and WMI SetFeature calls for on/off brightness.
