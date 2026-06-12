# Research: sources/linux/drivers/platform/x86/huawei-wmi.c

## Purpose

`huawei-wmi.c` implements Huawei laptop extras: hotkey input, microphone mute LED control, battery charge thresholds, Fn-lock state, and debugfs access to raw HWMI calls.

## Important APIs/Data Structures

- GUIDs include `HWMI_METHOD_GUID`, `HWMI_EVENT_GUID`, and legacy WMI0 event/query GUIDs.
- `union hwmi_arg` packs a 64-bit command and argument bytes.
- `struct quirk_entry` controls battery reset behavior, EC micmute workaround, and brightness-key reporting.
- `struct huawei_wmi` stores feature availability, debugfs state, LED class device, device pointer, and WMI mutex.
- `huawei_wmi_cmd()` is the central command helper that handles both package and 0x104-byte buffer return formats.
- Battery integration uses `struct acpi_battery_hook huawei_wmi_battery_hook`.

## Control Flow

Module init allocates global state, applies DMI and module-parameter quirks, registers a platform driver, and creates a platform device. Probe installs input notify handlers for any available event GUID, then if the method GUID exists it initializes the WMI mutex, LED, Fn-lock sysfs, battery sysfs/hooks, and debugfs. Hotkey notifications map event codes through `sparse_keymap`, with legacy `0x80` events requiring a WMI0 query. Battery and Fn-lock sysfs handlers call `huawei_wmi_cmd()` with command-specific packed arguments. Remove unregisters notify handlers and method-backed interfaces.

## Dependencies

The file depends on ACPI/WMI, sparse-keymap input, LED class, debugfs, DMI, power_supply, ACPI battery hooks, mutexes, and platform devices.

## Integration Points

Userspace sees a Huawei WMI input device, `platform::micmute` LED, battery charge-threshold sysfs files on both the platform device and batteries, `fn_lock_state`, and `debugfs/huawei-wmi/{arg,call}`. Firmware integration uses both modern HWMI and legacy WMI0 paths.

## Risks

`huawei_wmi_cmd()` temporarily advances `obj->buffer.pointer` for 0x104-byte buffers before freeing the original ACPI allocation through `out.pointer`, so assumptions about pointer ownership are subtle. Some models require retrying commands after a nonzero status. Battery threshold parsing searches nonzero bytes and may be sensitive to firmware layout changes. Debugfs exposes raw firmware calls and should remain diagnostic-only.

## Test/Build Signals

Build requires WMI, input, LED, debugfs, and ACPI battery support. Runtime validation should cover event GUID variants, brightness-key quirk filtering, micmute LED through HWMI and EC workaround paths, battery threshold get/set including reset quirk, Fn-lock availability probing, debugfs command dumping, and cleanup on platform device removal.
