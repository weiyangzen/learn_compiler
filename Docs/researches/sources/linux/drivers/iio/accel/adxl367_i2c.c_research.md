# Research: sources/linux/drivers/iio/accel/adxl367_i2c.c

## Purpose
This file is the I2C transport wrapper for ADXL367. It creates an I2C regmap, implements FIFO reads using no-increment reads, and delegates all device behavior to the shared ADXL367 core.

## Important APIs/data structures
`struct adxl367_i2c_state` stores the regmap used by the FIFO callback. `adxl367_i2c_regmap_config` configures 8-bit registers and values and marks the FIFO data register as readable without address increment. `adxl367_i2c_ops` provides `adxl367_i2c_read_fifo()`.

## Control flow
`adxl367_i2c_probe()` allocates transport state, initializes the I2C regmap, stores it in state, and calls `adxl367_probe()` with the I2C ops and `client->irq`. FIFO reads call `regmap_noinc_read()` on the I2C FIFO data register for `fifo_entries * sizeof(__be16)` bytes.

## Dependencies
The file depends on Linux I2C, module/device ID tables, regmap, and `adxl367.h`. It imports the `IIO_ADXL367` namespace to access the shared probe symbol.

## Integration points
Device matching is through I2C ID `"adxl367"` and OF compatible `"adi,adxl367"`. The bus wrapper integrates with the core at the `adxl367_probe()` call and through the FIFO callback used by the core IRQ path.

## Risks
The no-increment register whitelist must include the correct FIFO register or regmap may reject FIFO reads. The wrapper does not validate IRQ presence; if platform data omits IRQ, the core's IRQ request path determines failure behavior. FIFO read sizing must remain aligned with the core's `__be16` sample expectation.

## Test/build signals
Build signals are successful module compilation and namespace import. Runtime signals are regmap initialization, successful core probe, and buffered reads draining FIFO through `regmap_noinc_read()` without errors.
