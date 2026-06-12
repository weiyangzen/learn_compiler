# Research: sources/linux/drivers/misc/lis3lv02d/lis3lv02d_i2c.c

## Purpose

This file is the I2C transport glue for the LIS3LV02D accelerometer core. It supplies SMBus read/write/block-read callbacks, regulator control, device-tree/platform-data parsing, runtime PM operations, and I2C probe/remove wiring around the shared `lis3_dev` core instance.

## Important APIs/Data Structures

- `lis3_i2c_write()`, `lis3_i2c_read()`, and `lis3_i2c_blockread()` implement core bus callbacks.
- `lis3_reg_ctrl()` enables or disables `Vdd` and `Vdd_IO` regulators and waits after power-on.
- `lis3_i2c_init()` powers the chip and enables axes in `CTRL_REG1`.
- `lis3lv02d_i2c_probe()` populates `lis3_dev` with I2C callbacks, IRQ, axis mapping, regulators, PM device, and platform data before calling `lis3lv02d_init_device()`.
- `lis3_pm_ops` defines system sleep and runtime PM callbacks.
- I2C IDs include `"lis3lv02d"` and `"lis331dlh"`; OF matching supports `"st,lis3lv02d"`.

## Control Flow

- Probe optionally parses OF properties into platform data, applies platform axis overrides and resource setup callbacks, acquires regulators, fills `lis3_dev`, stores it as I2C client data, powers regulators for initialization, calls the core init, and turns regulators back off for runtime PM ownership.
- If platform data requests block reads and the adapter supports I2C block SMBus operations, the core uses auto-increment block reads for sample collection.
- Remove releases platform resources, disables joystick/freefall interfaces, removes sysfs/runtime PM state through the core, and frees regulators.
- Runtime suspend powers the sensor off via the core; runtime resume powers it on.
- System suspend keeps wakeup-capable sensors on if needed, otherwise powers them down when not already runtime suspended.

## Dependencies

- I2C SMBus byte and block APIs, regulator bulk APIs, PM runtime/system sleep, OF matching/parsing through the core, and the common `lis3lv02d` exported APIs.
- Platform data may provide setup/release resource callbacks and axis/IRQ/self-test configuration.

## Integration Points

- Binds to I2C devices named `lis3lv02d` or `lis331dlh`, or OF nodes compatible with `st,lis3lv02d`.
- Exposes all userspace interfaces through the common core: faux sysfs, input device, and optional `/dev/freefall`.
- Regulator supply names are `"Vdd"` and `"Vdd_IO"`.

## Risks

- `lis3_i2c_read()` writes the raw return value into `u8` and returns zero, so negative SMBus errors are not propagated correctly.
- The global `lis3_dev` means multiple I2C devices cannot be handled independently.
- OF-created platform data is stored in the global core object and is not explicitly freed on remove in this file.
- Probe turns regulators off after core init even when failures after regulator acquisition occur, so error paths must preserve regulator/resource ordering.

## Test/Build Signals

- Build signal: `CONFIG_SENSORS_LIS3_I2C` with I2C, regulator, input, OF optional, and PM combinations.
- Probe signal: regulators are acquired, `WHO_AM_I` can be read, and core sysfs/input devices appear.
- Runtime PM signal: reads through sysfs/input wake the chip and later suspend it.
- Block-read signal: with platform `LIS3_USE_BLOCK_READ` and adapter support, axis reads use I2C block data.
