# Research: sources/linux/drivers/sbus/char/envctrl.c

## Purpose
Implements the legacy SUNW environment-control driver for systems using a PCF8584 I2C controller with ADC/GPIO child devices for temperatures, voltages, fans, global address, and shutdown monitoring.

## Important APIs/Data Structures
Important register and status definitions model PCF8584 control/status bits and firmware monitor types. `struct pcf8584_channel`, `struct pcf8584_tblprop`, and `struct i2c_child_t` describe firmware-defined channels, translation tables, masks, and monitor types. File operations are `envctrl_read`, `envctrl_ioctl`, `envctrl_open`, and `envctrl_release`; the misc device is `/dev/envctrl` at `ENVCTRL_MINOR`. The `kenvctrld` thread monitors CPU temperatures against `shutdown_temperature`.

## Control Flow
Probe maps the I2C controller, walks OF children named `gpio` and `adc`, initializes each child from `reg`, `translation`, `tables`, `channels-description`, `warning-temp`, `shutdown-temp`, and `channels-in-use` properties, programs the PCF8584 controller, registers the misc device, and starts `kenvctrld`. Ioctl selects the next read command and optional CPU index. Read dispatches to the selected monitor, performs I2C ADC/GPIO reads, translates table data where needed, and copies compact status bytes or ASCII temperature data to user space. The kernel thread polls CPU temperatures and calls `orderly_poweroff(true)` when the shutdown threshold is reached.

## Dependencies
Depends on SPARC OF platform data, `asm/envctrl.h` user ABI constants, PCF8584-compatible MMIO access, miscdevice infrastructure, user-copy APIs, kthreads, delays, and reboot/poweroff support.

## Integration Points
The OF match binds `i2c` nodes compatible with `i2cpcf,8584`. User space drives the ABI by issuing `ENVCTRL_RD_*` ioctls followed by reads. Firmware properties define how raw channel data maps to CPU, motherboard, SCSI, Ethernet, voltage, fan, and global-address monitors.

## Risks
The driver uses global state for the controller, child list, thresholds, and selected CPU, so only one device instance is supported. Several firmware properties are copied without much validation, and missing `tables` after allocation can leak until remove/error cleanup. The read path ignores the user `count` and relies on ioctl-selected state. Hardware polling loops use fixed busy waits, and shutdown policy depends on valid firmware temperature tables.

## Test/Build Signals
Build with `CONFIG_ENVCTRL` on PCI/SPARC64. Runtime tests should verify probe with realistic OF child properties, every `ENVCTRL_RD_*` ioctl/read pair, translation table decoding, fan/voltage/global-address masks, CPU threshold polling, error paths for absent monitors, and cleanup of mapped registers and allocated tables.
