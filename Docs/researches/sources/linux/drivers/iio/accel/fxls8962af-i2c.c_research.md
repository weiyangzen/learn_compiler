# Research: sources/linux/drivers/iio/accel/fxls8962af-i2c.c

## Purpose

This file is the I2C transport wrapper for the NXP FXLS8962AF-family accelerometer core. It initializes the I2C regmap and delegates all device behavior to the shared core.

## Important APIs/Data Structures

`fxls8962af_probe()` calls `devm_regmap_init_i2c()` using `fxls8962af_i2c_regmap_conf` and then calls `fxls8962af_core_probe()`. `fxls8962af_id[]` lists I2C modaliases for FXLS8962AF, FXLS8964AF, FXLS8967AF, and FXLS8974CF. `fxls8962af_of_match[]` lists OF compatibles for FXLS8962AF and FXLS8964AF.

## Control Flow

Probe creates the regmap and passes device, regmap, and IRQ to the core. The file does not implement remove because core resources are devm-managed through the core probe path and PM cleanup action.

## Dependencies

The wrapper depends on Linux I2C, regmap I2C support, module matching, and exported `IIO_FXLS8962AF` symbols. PM callbacks are supplied by `fxls8962af_pm_ops`.

## Integration Points

The driver registers as `fxls8962af_i2c`. The shared core uses `i2c_verify_client()` during FIFO reads to apply the FXLS8962AF I2C burst-read erratum workaround, making this transport identity observable in the core.

## Risks

The OF match table omits FXLS8967AF and FXLS8974CF even though the I2C ID table and core support them. Any I2C device using FXLS8962AF FIFO must rely on the core erratum workaround. No transport-local remove means core devm cleanup must remain complete.

## Test/Build Signals

Build with I2C and the FXLS8962AF core. Runtime checks include I2C regmap creation, WHO_AM_I matching in the core, raw reads, IRQ/FIFO operation when IRQ is present, the I2C erratum read path on FXLS8962AF, and runtime/system PM callbacks.
