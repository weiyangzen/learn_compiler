# Research: sources/linux/drivers/input/touchscreen/hycon-hy46xx.c

## Purpose
`hycon-hy46xx.c` is an I2C/regmap driver for HYCON HY46xx capacitive touch controllers. It reports up to eleven multitouch contacts and exposes many controller tuning/status registers through sysfs.

## Important APIs/Data Structures
`struct hycon_hy46xx_data` stores client, input, touchscreen properties, regulator, reset GPIO, mutex, regmap, and cached settings. `struct hycon_hy46xx_attribute` maps sysfs attributes to register addresses, cached fields, and allowed ranges. Core functions are `hycon_hy46xx_probe()`, `hycon_hy46xx_isr()`, `hycon_hy46xx_setting_show()`, `hycon_hy46xx_setting_store()`, default/property loading, and parameter reading.

## Control Flow
Probe enables `vcc`, optionally toggles reset, initializes input and regmap, applies device-property defaults, reads controller parameters, configures MT slots, requests IRQ, and registers input. IRQ bulk-reads the report packet from register 0, validates checksum, iterates 11 fixed touch slots, skips reserved events, decodes ID/X/Y/type, reports active slots, performs pointer emulation, and syncs. Sysfs show reads live register values and updates cache; store validates bounds, writes regmap, and updates cache under mutex.

## Dependencies
The file depends on I2C, regmap, GPIO, regulator, IRQ threading, input MT, touchscreen properties, sysfs attribute groups, and device properties.

## Integration Points
I2C/OF tables match HY4613/HY4614/HY4621/HY4623/HY4633/HY4635. Sysfs attributes expose threshold, glove, speed, noise filter, gain, edge offset, firmware/library/chip IDs, and bootloader version.

## Risks
The checksum length is taken from the packet itself, so malformed packets could cause validation over unexpected ranges unless the controller follows the fixed report format. Sysfs writes modify controller behavior live. Reset sleeps for one second after toggling, so probe latency is high.

## Test/Build Signals
`module_i2c_driver()`, I2C/OF tables, async probe preference, and attribute groups are build signals. Runtime logs cover checksum errors, fetch failures, default-setting failures, IRQ request failures, and registration failures.
