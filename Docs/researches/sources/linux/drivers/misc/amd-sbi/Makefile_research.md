# Research: sources/linux/drivers/misc/amd-sbi/Makefile

## Purpose
Builds the AMD SB-RMI driver as a composite object.

## Important APIs/Data Structures
`sbrmi-i2c-objs` always includes `rmi-i2c.o` and `rmi-core.o`. `sbrmi-i2c-$(CONFIG_AMD_SBRMI_HWMON)` conditionally adds `rmi-hwmon.o`. `obj-$(CONFIG_AMD_SBRMI_I2C)` controls final inclusion.

## Control Flow
No runtime flow exists in this file. Build-time conditionals decide whether the hwmon helper implementation replaces the inline no-op declared in `rmi-core.h`.

## Dependencies
Depends on `CONFIG_AMD_SBRMI_I2C` and optional `CONFIG_AMD_SBRMI_HWMON`.

## Integration Points
Links bus probing, miscdevice/ioctl protocol handling, and optional hwmon power attributes into one module named by Kconfig help as `sbrmi-i2c`.

## Risks
Because I3C support is built into the same object, disabling I2C naming assumptions in tests is important. Missing `rmi-hwmon.o` should still link through the static inline stub.

## Test/Build Signals
Build should produce no unresolved references to `create_hwmon_sensor_device()` in both hwmon-enabled and disabled cases. Module packaging should include `rmi-core` ioctl support regardless of hwmon selection.
