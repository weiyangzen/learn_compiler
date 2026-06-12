# Research: sources/linux/drivers/iio/imu/smi330/smi330_i2c.c

## Purpose

This file provides the I2C transport wrapper for the Bosch SMI330 core driver. It implements the SMI330 I2C frame format as a custom regmap bus, then delegates all device functionality to `smi330_core_probe()`.

## Important APIs/Data Structures

- `struct smi330_i2c_priv` stores the `i2c_client` and a receive buffer large enough for dummy bytes plus a full SMI330 scan.
- `smi330_regmap_i2c_read()` performs a two-message I2C transfer and strips the two protocol dummy bytes from the response.
- `smi330_regmap_i2c_write()` writes register plus payload using `i2c_smbus_write_i2c_block_data()`.
- `smi330_i2c_probe()` allocates private transport data, initializes the custom regmap, and calls the shared core probe.
- `smi330_i2c_device_id[]` and `smi330_of_match[]` provide modalias and OF matching.

## Control Flow

- Probe allocates `smi330_i2c_priv`, stores the client pointer, initializes regmap with `smi330_regmap_bus` and `smi330_regmap_config`, then enters the shared core.
- Reads write the register address first, then read two dummy bytes followed by register data; the returned data is copied into regmap's value buffer.
- Writes split the first byte as register address and write the remaining bytes as block payload.

## Dependencies

- I2C core, `i2c_transfer()`, and SMBus block write support.
- Shared SMI330 header for regmap config and core probe declaration.
- Regmap custom bus callbacks.
- Module namespace import `IIO_SMI330`.

## Integration Points

- Binds to I2C ID `smi330` and OF compatible `bosch,smi330`.
- Supplies bus-specific framing while relying on the core for IIO registration, interrupts, and buffering.
- Uses a fixed maximum read buffer sized for two dummy bytes plus all six scan channels.

## Risks

- Read size validation rejects transfers larger than the fixed scan-sized buffer; future core bulk reads must stay within that limit.
- I2C transfer success is accepted for any nonnegative return; a short transfer count that is not `ARRAY_SIZE(msgs)` is not explicitly treated as an error.
- The SMBus block write path assumes the adapter supports the needed block write operation for SMI330 register payloads.

## Test/Build Signals

- Build signal: module registration through `module_i2c_driver(smi330_i2c_driver)`.
- Probe signal: regmap initialization should succeed before core reset and chip initialization.
- Protocol signal: register reads should return data after skipping exactly two dummy bytes.
- Namespace signal: module must import `IIO_SMI330`.
