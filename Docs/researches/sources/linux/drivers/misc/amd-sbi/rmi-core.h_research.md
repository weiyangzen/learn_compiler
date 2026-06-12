# Research: sources/linux/drivers/misc/amd-sbi/rmi-core.h

## Purpose
Defines shared SB-RMI register constants, message ids, per-device state, and internal function prototypes.

## Important APIs/Data Structures
`enum sbrmi_reg` names SB-RMI control, status, inbound, outbound, interrupt, and thread registers. `enum sbrmi_msg_id` names package power mailbox commands. `struct sbrmi_data` holds the miscdevice, regmap, protocol mutex, cached maximum power limit, static address, and revision. Prototypes include `rmi_mailbox_xfer()`, `create_hwmon_sensor_device()`, and `create_misc_rmi_device()`.

## Control Flow
The header has no executable flow. Conditional compilation supplies a no-op `create_hwmon_sensor_device()` when `CONFIG_AMD_SBRMI_HWMON` is disabled.

## Dependencies
Includes miscdevice, mutex, I2C, platform device, regmap, and APML UAPI headers. Consumers require regmap-backed access to the SB-RMI device.

## Integration Points
Included by `rmi-core.c`, `rmi-i2c.c`, and `rmi-hwmon.c`. It is the glue between bus discovery, protocol transactions, miscdevice registration, and optional hwmon registration.

## Risks
Register enum values are protocol ABI with the device firmware. Any change can break hardware communication. The inline hwmon stub means probe succeeds without hwmon, so tests must account for optional sensor absence.

## Test/Build Signals
Compile should succeed in hwmon-enabled and disabled configurations. Runtime tests should verify that `dev_static_addr` produces stable miscdevice names and that cached revision/max-power values are populated before consumers use them.
