# Research: sources/linux/drivers/input/touchscreen/ili210x.c

## Purpose
`ili210x.c` is an I2C driver for several Ilitek ILI2xxx touchscreen families, including ILI210x, ILI2117, ILI2120, and ILI251x. It supports IRQ or polling event collection, optional calibration, and ILI251x firmware update/status sysfs.

## Important APIs/Data Structures
`struct ili2xxx_chip` contains per-family callbacks and feature flags for read method, touch parsing, polling continuation, max touches, resolution, calibration, firmware protocol, and pressure. `struct ili210x` stores client, input, reset GPIO, properties, chip descriptor, cached firmware/kernel/protocol/mode data, and a stop flag. Major functions include `ili210x_i2c_probe()`, `ili210x_process_events()`, `ili210x_report_events()`, `ili210x_firmware_update_store()`, and ILI251x firmware helpers.

## Control Flow
Probe selects chip data from OF/I2C ID, optionally hardware-resets, allocates input, sets MT axes, caches firmware state where supported, parses properties, initializes slots, requests IRQ or polling, installs a stop action, and registers input. Event processing repeatedly reads family-specific touch data, parses each slot through the chip callback, reports MT slots and optional pressure, and continues polling while the packet or current touch state requires it. ILI251x firmware update converts ihex records to a 64 KiB buffer, disables IRQ, switches boot modes, writes dataflash/application blocks with CRC checks, resets, and refreshes cached state.

## Dependencies
The file depends on I2C, ihex firmware loading, CRC-CCITT, GPIO reset, input MT, touchscreen properties, polling input support, sysfs attributes, and endian helpers.

## Integration Points
It registers an I2C driver `ili210x_i2c`, I2C/OF match tables, and sysfs attributes for calibration plus ILI251x firmware version, kernel version, protocol version, mode, and firmware update.

## Risks
Firmware update is invasive and depends on exact ILI251x command sequencing and CRC behavior. Some families have different packet sizes and checksum rules. Polling loops rely on `priv->stop` for teardown. A duplicated function declaration line and duplicate `return 0` are visible in the source and are worth checking during build.

## Test/Build Signals
`module_i2c_driver()`, device tables, and attribute groups are build/autoload signals. Runtime logs show touch-read failures, firmware cache/update errors, invalid resolution recovery, IRQ setup failures, and polling setup failures.
