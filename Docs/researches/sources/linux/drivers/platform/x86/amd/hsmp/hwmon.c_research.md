# Research: sources/linux/drivers/platform/x86/amd/hsmp/hwmon.c

## Purpose
`hwmon.c` exposes a minimal AMD HSMP power sensor interface through the Linux hwmon subsystem.

## Important APIs/Data Structures
It defines `hsmp_hwmon_ops`, `hsmp_info`, and `hsmp_chip_info`. The device driver data stores the socket index cast through `uintptr_t`. Supported hwmon attributes are power input, power cap, and power cap max.

## Control Flow
`hsmp_create_sensor` registers a hwmon device with per-socket data. Reads translate hwmon power attributes into HSMP GET messages and convert returned milliwatts to microwatts. Writes support only `hwmon_power_cap`, converting microwatts to milliwatts and sending `HSMP_SET_SOCKET_POWER_LIMIT`.

## Dependencies
It depends on HWMON core, units conversion constants, HSMP message definitions, and the common `hsmp_send_message` export.

## Integration Points
ACPI and platform front ends call `hsmp_create_sensor` after mailbox initialization. Users consume values through standard hwmon sysfs files.

## Risks
Only power sensors are supported; all other types return `-EOPNOTSUPP`. Unit conversion assumes HSMP firmware uses milliwatts. The socket index cast must remain valid across pointer-sized architectures used by this x86 driver.

## Test/Build Signals
Build with `CONFIG_HWMON=y` should include this file in `hsmp_common`. Runtime tests should read input/cap/cap_max, write cap, verify unit scaling, and confirm unsupported attrs are hidden.
