# Research: sources/linux/drivers/iio/accel/fxls8962af.h

## Purpose

This header defines the bus-to-core interface for the NXP FXLS8962AF-family IIO accelerometer driver. It lets I2C and SPI wrappers share one core implementation.

## Important APIs/Data Structures

The anonymous enum assigns indices for `fxls8962af`, `fxls8964af`, `fxls8967af`, and `fxls8974cf`, used by ID tables and core chip info. The header declares `fxls8962af_core_probe()`, `fxls8962af_pm_ops`, `fxls8962af_i2c_regmap_conf`, and `fxls8962af_spi_regmap_conf`.

## Control Flow

Transport drivers include this header, create a regmap using the transport-appropriate config, and call `fxls8962af_core_probe()` with the device and IRQ. PM callbacks are wired through the exported PM ops.

## Dependencies

The header forward-declares `struct regmap` and `struct device` and otherwise has minimal dependencies. The exported symbols are implemented by `fxls8962af-core.c`.

## Integration Points

Both bus wrappers import namespace `IIO_FXLS8962AF` and use these declarations as their only shared API. The enum values also tie bus ID tables to the set of supported chips in the core.

## Risks

The enum is not strongly typed and relies on table-order consistency. Adding a new chip requires coordinated updates to this header, core chip table, and bus match tables.

## Test/Build Signals

Build signals are successful compilation of the core and both bus wrappers. Interface changes should be checked by building both I2C and SPI modules and verifying that PM/regmap symbols remain exported in the expected namespace.
