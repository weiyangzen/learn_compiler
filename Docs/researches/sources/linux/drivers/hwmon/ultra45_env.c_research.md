# Research: sources/linux/drivers/hwmon/ultra45_env.c

## Purpose
This file implements a platform hwmon driver for the Sun Ultra45 PIC16F747 environmental monitor. It exposes fan speed/faults, temperature readings, controller status bits, firmware version, and a fixed device name through legacy hwmon sysfs attributes.

## Important APIs/Data Structures
`struct env` stores the MMIO register base, a spinlock for indirect register access, and the registered hwmon device. `env_read()` and `env_write()` serialize indirect PIC register access through `REG_ADDR` and `REG_DATA`. Fan conversion macros translate one-byte period values to RPM and back. Sensor attributes are declared with `SENSOR_DEVICE_ATTR()` and collected in `env_attributes`.

## Control Flow
`env_probe()` allocates state, initializes the spinlock, maps the OF resource with `of_ioremap()`, creates the sysfs group, registers a hwmon device, and stores platform driver data. `env_remove()` removes the sysfs group, unregisters hwmon, and unmaps the resource.

Sysfs reads call direct helpers: fan speed reads indirect fan period registers, fan faults read the fan status bitmap, temperatures read consecutive indirect temperature registers and subtract 64, status bits read `REG_STAT`, and firmware version returns the upper nibble of `REG_STAT`. Fan speed writes parse RPM, reject zero, convert to period, and write the matching fan register.

## Dependencies
The driver depends on platform devices, OF matching, MMIO accessors, hwmon/hwmon-sysfs, spinlocks, and SPARC-style OF resources. It uses legacy `hwmon_device_register()` plus a manually created sysfs group instead of the newer hwmon channel-info API.

## Integration Points
Integration is via OF match name `env-monitor` and compatible `SUNW,ebus-pic16f747-env`, `module_platform_driver(env_driver)`, the manual `env_group`, and the hwmon core. The exported attribute names are board-specific, such as `cpu0_temp`, `fire_temp`, `psu_fan_fault`, and `tpm_self_test_passed`, rather than generic `temp*_input` only.

## Risks
The driver exposes nonstandard legacy attribute names, so generic hwmon consumers may need configuration. Temperature conversion is a simple signed byte minus 64 and assumes the PIC firmware's encoding. Fan speed programming writes only the high byte of a period value and rejects zero RPM. `show_stat_bit()` and `show_fwver()` read `REG_STAT` without the indirect-access spinlock, which is acceptable for direct registers but means status can change asynchronously.

## Test/Build Signals
Build signals are the OF device table, `module_platform_driver(env_driver)`, module version metadata, and the manual sysfs attribute group. Tests should cover probe error unwinding for map/sysfs/hwmon failures, fan RPM conversion edge cases, and sysfs read formatting for each board-specific attribute.
