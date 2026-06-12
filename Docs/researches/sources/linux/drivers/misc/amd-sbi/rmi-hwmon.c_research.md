# Research: sources/linux/drivers/misc/amd-sbi/rmi-hwmon.c

## Purpose
Exposes SB-RMI package power readings and power cap controls through the Linux hwmon interface.

## Important APIs/Data Structures
`sbrmi_read()` implements `hwmon_power_input`, `hwmon_power_cap`, and `hwmon_power_cap_max`. `sbrmi_write()` implements writable `hwmon_power_cap`. `sbrmi_is_visible()` sets file modes. `sbrmi_chip_info` and `sbrmi_info` describe the hwmon channel. `create_hwmon_sensor_device()` registers the hwmon device.

## Control Flow
Read calls validate sensor type, map the attribute to a mailbox command or cached max limit, call `rmi_mailbox_xfer()` when needed, and convert milliwatts to microwatts. Write calls validate the power cap attribute, convert microwatts to milliwatts, clamp to `[0, pwr_limit_max]`, then send `SBRMI_WRITE_PKG_PWR_LIMIT`.

## Dependencies
Depends on HWMON, APML UAPI message definitions, and `rmi-core.h` for `struct sbrmi_data` and mailbox transfer.

## Integration Points
`rmi-i2c.c` calls `create_hwmon_sensor_device()` during common probe after caching `pwr_limit_max`. Userspace sees standard hwmon power files rather than APML ioctls.

## Risks
Power cap writes silently clamp rather than rejecting out-of-range values. If cached `pwr_limit_max` is stale or probe-time mailbox read was wrong, hwmon max and clamping will be wrong.

## Test/Build Signals
Build only when `CONFIG_AMD_SBRMI_HWMON=y`. Runtime validation should check `power1_input`, `power1_cap`, `power1_cap_max`, unit conversion by 1000, cap writes, and mailbox error propagation.
