# Research: sources/linux/drivers/mfd/aat2870-core.c

## Purpose
`aat2870-core.c` is the core MFD driver for the AnalogicTech AAT2870. It provides serialized I2C register access with a software cache, optional enable-GPIO control, debugfs register inspection, suspend/resume register restore, and MFD child registration for backlight and LDO regulators.

## Important APIs and Data Structures
- `aat2870_regs[]` is the register cache metadata table with readable, writeable, and default value fields.
- `aat2870_devs[]` defines one backlight child and four regulator children.
- Internal I/O functions are `__aat2870_read()`, `__aat2870_write()`, `aat2870_read()`, `aat2870_write()`, and `aat2870_update()`.
- Power helpers are `aat2870_enable()` and `aat2870_disable()`.
- Optional debugfs uses `aat2870_reg_fops` and `aat2870_init_debugfs()`.
- I2C entry points are `aat2870_i2c_probe()`, suspend/resume PM ops, and `aat2870_init()`.

## Control Flow
Probe allocates `struct aat2870_data`, stores platform data hooks and register callbacks, initializes the I/O mutex, calls an optional board `init()` hook, requests the enable GPIO if present, enables the chip, overlays child platform data from `pdata->subdevs`, registers all MFD cells, and creates debugfs when enabled.

Reads return cached values for non-readable registers and perform I2C send/recv for readable registers. Writes validate address and writeability, perform a two-byte I2C write, and update the cache. Resume enables the chip and rewrites every writeable cached register.

## Dependencies
- `MFD_AAT2870_CORE` is bool-only and depends on built-in I2C, GPIO support, and legacy GPIOLIB.
- Uses MFD core, GPIO, debugfs, I2C, regulator init data, and platform data definitions from `linux/mfd/aat2870.h`.
- Child backlight and regulator drivers must be enabled separately.

## Integration Points
- Registered at `subsys_initcall(aat2870_init)`.
- `sources/linux/drivers/mfd/Makefile` builds `aat2870-core.o` under `CONFIG_MFD_AAT2870_CORE`.
- Platform data controls enable pin, board init/uninit hooks, and per-child platform data.
- Debugfs exposes a `regs` file under the I2C client's debugfs directory.

## Risks
- Probe dereferences `pdata` without checking for NULL, so non-platform-data instantiation can crash.
- `aat2870_reg_write_file()` parses the address and value from the same string pointer without advancing past the first token, so debugfs writes may not work as intended.
- The global `aat2870_regs[]` cache is assigned directly to each device, so multiple devices would share cached register state.
- There is no remove path shown in this file; devm cleans allocations/GPIOs, but explicit disable/uninit on unbind is not represented.
- The optional `uninit` platform hook is stored but not used in the visible control flow.

## Test and Build Signals
- Build with `CONFIG_MFD_AAT2870_CORE=y`, I2C, GPIOLIB, and GPIOLIB_LEGACY.
- Probe tests should include valid platform data, absent/invalid enable GPIO, child platform-data matching, and MFD child creation.
- Runtime tests should validate cached reads, write/update masking, suspend/resume restore, and debugfs register dump/write behavior.
