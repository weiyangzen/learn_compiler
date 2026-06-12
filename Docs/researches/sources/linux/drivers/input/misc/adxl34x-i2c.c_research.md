# Research: sources/linux/drivers/input/misc/adxl34x-i2c.c

## Purpose
This file is the I2C/SMBus transport wrapper for the ADXL345/ADXL346 accelerometer core. It implements byte read/write and block-read operations, selects the best block transport supported by the adapter, and registers an I2C driver that delegates device setup to `adxl34x_probe()`.

## Important APIs and Data Structures
The main integration object is `struct adxl34x_bus_ops`, populated as `adxl34x_smbus_bops` or `adxl34x_i2c_bops`. Both use SMBus byte access for register reads/writes; the first uses `i2c_smbus_read_i2c_block_data()` for block reads, while the second uses explicit `i2c_master_send()` followed by `i2c_master_recv()`.

`adxl34x_i2c_probe()` is the only probe path. Matching is via the `adxl34x_id` I2C table and the OF compatibles `adi,adxl345` and deprecated `adi,adxl34x`.

## Control Flow
Probe first requires `I2C_FUNC_SMBUS_BYTE_DATA`. It then calls `adxl34x_probe(&client->dev, client->irq, false, bops)`, where `bops` is chosen based on whether the adapter supports SMBus I2C block reads. On success it stores the returned core state with `i2c_set_clientdata()`.

The driver structure exposes `adxl34x_groups` as device sysfs groups and `adxl34x_pm` as sleep PM operations.

## Dependencies
This file depends on Linux I2C, OF matching, PM, input bus constants, and local `adxl34x.h`. All sensor semantics, input registration, sysfs attributes, IRQ handling, and power management live in `adxl34x.c`.

## Integration Points
The wrapper connects I2C device discovery to the shared ADXL34x core. Device tree nodes should prefer specific ADXL345/ADXL346-compatible values, though this file only lists ADXL345 because ADXL346 is detected at runtime by the core.

## Risks
Adapters lacking SMBus byte data are rejected. The fallback raw I2C block path returns `-EIO` when fewer bytes than requested are received, but single-byte register read/write errors are passed through directly to core code. The wrapper passes `fifo_delay_default=false`; any required FIFO timing compensation on unusual I2C controllers must be handled elsewhere.

## Test and Build Signals
Build success requires `adxl34x_probe`, `adxl34x_pm`, and `adxl34x_groups` from the core. Runtime signals include successful I2C probe, no adapter-functionality errors, a registered `ADXL34x accelerometer` input device, working sysfs attributes from the core, and valid block reads of X/Y/Z samples through both SMBus-block-capable and fallback adapters.
