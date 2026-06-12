# Research: sources/linux/drivers/platform/x86/bitland-mifs-wmi.c

## Purpose

`bitland-mifs-wmi.c` implements support for Bitland notebook MIFS/MiInterface WMI devices. It handles a control WMI GUID for platform profile, hwmon, keyboard backlight, GPU/keyboard modes, and fan boost, plus an event WMI GUID for hotkeys and state-change notifications.

## Important APIs and Data Structures

- `struct bitland_mifs_input` and `struct bitland_mifs_output` are packed 32-byte WMI payloads containing operation, function, and 28 bytes of payload/data.
- `struct bitland_mifs_event` is the packed event payload with event type, event ID, low/high value bytes, and reserved bytes.
- `struct bitland_mifs_wmi_data` stores the WMI device, WMI-call mutex, keyboard LED, notifier block, input device, hwmon device, platform-profile device, and saved profile.
- `bitland_mifs_wmi_call()` serializes calls and invokes either a procedure for set/no-output operations or a method for get/output operations.
- A global blocking notifier chain bridges notifications received on the event WMI device to the control WMI device's LED, platform-profile, and hwmon registrations.
- `bitland_mifs_wmi_keymap` maps application, calculator, and browser event IDs to input key codes while ignoring several Fn chord events.

## Control Flow

The WMI driver matches two GUIDs with `.no_singleton = true`. Probe allocates per-WMI-device state and uses the match context to distinguish the event device from the control device.

For the event GUID, probe creates an input device named `"Bitland MIFS WMI hotkeys"`, installs the sparse keymap, and registers the input device. Event delivery later validates the event type, logs the event, reports mapped hotkeys, and broadcasts brightness/profile/hwmon updates through the notifier chain.

For the control GUID, probe registers a platform-profile device with four choices, an hwmon device for CPU temperature and three fans, a keyboard-backlight LED with hardware-change notification support, and a notifier callback. The callback updates LED brightness, notifies platform-profile userspace, or sends hwmon fan input notifications.

Platform profile reads `WMI_FN_SYSTEM_PER_MODE` and maps firmware profile values to low-power, balanced, balanced-performance, or performance. Writes map profile choices back to firmware values. Higher performance modes are accepted only when the system is externally powered and the AC adapter type is the expected circular-hole DC input rather than USB-C.

Hwmon reads CPU temperature and fan speeds through `WMI_FN_CPU_THERMOMETER` and `WMI_FN_FAN_SPEEDS`. Keyboard LED brightness reads/writes `WMI_FN_RGB_KB_BRIGHTNESS`. Sysfs attributes expose `gpu_mode`, `kb_mode`, and write-only `fan_boost`.

Suspend stores the active platform profile, and resume restores it.

## Dependencies

The file depends on ACPI/WMI, hwmon, input sparse keymaps, LED class devices, blocking notifier chains, platform profile, power-supply system supply status, PM sleep helpers, sysfs, packed unaligned access helpers, and standard kernel device-managed resource APIs.

## Integration Points

- WMI control GUID: `B60BFB48-3E5B-49E4-A0E9-8CFFE1B3434B`.
- WMI event GUID: `46C93E13-EE9B-4262-8488-563BCA757FEF`.
- Userspace surfaces include platform profile, `bitland_mifs` hwmon, keyboard-backlight LED, hotkey input device, and platform sysfs attributes `gpu_mode`, `kb_mode`, and `fan_boost`.
- Event/control coordination uses the file-local blocking notifier chain so the event WMI device can notify resources registered by the control WMI device.

## Risks

- The two-GUID design assumes both devices bind and that notifier order is harmless; event notifications before control-device registration will not update LED/profile/hwmon consumers.
- Performance profile writes depend on `power_supply_is_system_supplied()` and AC adapter type. Firmware or power-supply reporting differences can reject valid user requests.
- Event payload parsing relies on `min_event_size` and packed struct layout; future firmware event formats need explicit compatibility handling.
- Sysfs mode strings are strict and firmware return values outside expected ranges return protocol errors.
- The source snapshot contains duplicated `case PLATFORM_PROFILE_LOW_POWER:` and duplicated `return count;` lines as written, so compile warnings or errors are important build signals for this file.

## Test and Build Signals

- Build coverage needs WMI, platform profile, hwmon, LED, input sparse keymap, power supply, PM sleep, notifier chains, and unaligned access helpers.
- Runtime validation should bind both GUIDs, verify get/set platform profiles under USB-C, DC, battery, and AC-present states, read fan and temperature hwmon values, update keyboard backlight, exercise `gpu_mode`, `kb_mode`, and `fan_boost`, and inject or observe WMI hotkey/fan/profile events.
- Useful logs include WMI call failures, unknown event IDs, unknown key warnings, platform-profile restore failures, and protocol errors from out-of-range firmware values.
