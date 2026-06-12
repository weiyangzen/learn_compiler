# Research: sources/linux/drivers/hwmon/cgbc-hwmon.c

## Purpose
This platform driver exposes Congatec Board Controller sensor readings as hwmon channels. It queries the parent MFD device for sensor metadata, maps controller sensor type/id fields to hwmon temp/voltage/current/fan channels, and registers a read-only `cgbc_hwmon` device.

## Important APIs and Data Structures
`struct cgbc_hwmon_sensor` stores the hwmon type, active flag, controller sensor index, hwmon channel, and label. `struct cgbc_hwmon_data` stores the parent `struct cgbc_device_data`, sensor count, and compact sensor array. Static label tables map controller ids to human-readable labels; voltage/current are split using `cgbc_hwmon_labels_in[]`.

Core helpers are `cgbc_hwmon_cmd()`, `cgbc_hwmon_probe_sensors()`, `cgbc_hwmon_find_sensor()`, `cgbc_hwmon_read()`, `cgbc_hwmon_is_visible()`, and `cgbc_hwmon_read_string()`.

## Control Flow
Probe obtains the parent CGBC device data, allocates state, calls `cgbc_hwmon_probe_sensors()`, and registers hwmon. Sensor probing sends command `0x77` for index 0 to learn total sensor count and first sensor metadata, then iterates each controller index. It decodes type and id from `data[1]`, validates the label range, records active state, and increments the visible sensor count only for recognized entries.

Reads find the sensor by hwmon type/channel, reissue the board-controller command for the stored controller index, combine `data[2]` and `data[3]` into a value, and multiply temperatures by 100 because the controller reports 0.1 C units.

## Dependencies
The driver depends on the `linux/mfd/cgbc.h` parent interface and `cgbc_command()`, platform device plumbing, bitfield helpers, and hwmon. It assumes the parent driver has stored `struct cgbc_device_data` in the parent device drvdata.

## Integration Points
It is an MFD child driver named `cgbc-hwmon`. Hwmon channel arrays declare the maximum known channels for temp, voltage, current, and fan; `is_visible()` hides absent or inactive channels. Labels provide the bridge from board-controller ids to userspace-readable names.

## Risks
`cgbc_hwmon_read()` and `read_string()` assume `is_visible()` prevented absent sensors; direct unexpected calls with missing sensors would dereference `NULL`. The controller does not differentiate voltage and current, so the driver relies on the static label/type split and offset adjustment in `cgbc_hwmon_find_sensor()`. Unknown firmware sensor ids are ignored.

## Test/Build Signals
Build should cover MFD CGBC headers and hwmon channel arrays. Runtime validation should include unknown sensor handling, inactive sensor hiding, current channel remapping after the 14 voltage entries, temperature scaling by 100, and failure propagation from `cgbc_command()`.
