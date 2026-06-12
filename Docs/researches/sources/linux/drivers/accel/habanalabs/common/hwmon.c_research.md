# Research: sources/linux/drivers/accel/habanalabs/common/hwmon.c

## Purpose
This file exposes Habanalabs telemetry and control sensors through the Linux hwmon subsystem. It converts firmware-reported sensor metadata into `hwmon_channel_info`, maps kernel hwmon enums to CPUCP protocol attributes, issues CPU messages for reads/writes, and registers/unregisters the hwmon device.

## Important APIs and data structures
`hl_build_hwmon_channel_info` parses the firmware-provided `struct cpucp_sensor` array, groups sensors by `enum hwmon_sensor_types`, adjusts legacy/new enum flag layouts, allocates per-type config arrays, and installs the resulting `channel_info` table into `hdev->hl_chip_info->info`.

`hl_read`, `hl_write`, and `hl_is_visible` implement the hwmon operations table `hl_hwmon_ops`.

Per-sensor accessors `hl_get_temperature`, `hl_set_temperature`, `hl_get_voltage`, `hl_get_current`, `hl_get_fan_speed`, `hl_get_pwm_info`, `hl_set_pwm_info`, `hl_set_voltage`, `hl_set_current`, `hl_set_power`, and `hl_get_power` all build `struct cpucp_packet` messages and send them through `asic_funcs->send_cpu_message`.

`hl_hwmon_init`, `hl_hwmon_fini`, and `hl_hwmon_release_resources` manage registration and heap cleanup.

## Control flow
Channel setup starts with `hl_build_hwmon_channel_info`. It scans the CPUCP sensor array until it finds a zeroed terminator, counts sensors per type, allocates one config array per active type plus one `hwmon_channel_info` object per type, fills each config array with adjusted flags, and publishes the pointer array to `hdev->hl_chip_info->info`.

After that, `hl_hwmon_init` checks whether hwmon is already initialized and whether CPU queues are enabled. If sensor info exists, it assigns `hl_hwmon_ops` and calls `hwmon_device_register_with_info`; otherwise it logs that no sensors are available.

At runtime, hwmon core calls `hl_read`/`hl_write`. Each function first requires `hl_device_operational`, then maps the kernel hwmon sensor type/attribute to the CPUCP enum in use. The code handles both newer firmware that advertises the same enum map as the kernel and legacy firmware that needs attribute/flag fixups.

The accessor helpers then package the request into `cpucp_packet`, call `send_cpu_message`, and convert the returned `u64` result into a `long` value for hwmon.

Teardown is split: `hl_hwmon_fini` unregisters the hwmon device, while `hl_hwmon_release_resources` frees the dynamically allocated `channel_info` tree.

## Dependencies
This file depends on Linux hwmon APIs, on `struct hl_device` sensor metadata in `asic_prop.cpucp_info` and firmware-boot status flags, and on the CPUCP message channel exposed by `hdev->asic_funcs->send_cpu_message`.

It also depends on enum/value alignment between kernel hwmon attributes and the device firmware’s CPUCP protocol, with compatibility code for legacy mappings.

## Integration points
The primary integration is with the hwmon subsystem. Once registered, standard hwmon user space reads and writes are translated here into firmware messages.

The file also depends on a prior firmware sensor discovery step that populates the CPUCP sensor array passed to `hl_build_hwmon_channel_info`, and on device lifecycle code to call init/fini/resource-release at the right times.

## Risks
The kernel-to-firmware enum mapping logic is the critical compatibility point. Incorrect `fixup_*` behavior would silently expose wrong attributes or mis-handle read/write requests on older firmware.

All actual sensor I/O depends on `send_cpu_message`; if CPU queues are unavailable or overloaded, hwmon requests will fail and often only emit ratelimited errors.

`hl_hwmon_release_resources` assumes ownership of the dynamically allocated `channel_info` tree. Double-free or mismatched lifecycle calls would be easy to introduce if init/fini ordering changes.

## Test and build signals
Build signals include compile-time branching on `_HAS_HWMON_HWMON_T_ENABLE`, which reflects kernel hwmon API differences.

Runtime signals include registration logs for sensor availability, ratelimited sensor read/write failures, and clear rejection with `-ENODEV` when the device is not operational.

Validation should cover both channel table construction and actual sensor access paths, especially on firmware versions with legacy attribute numbering.
