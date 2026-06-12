# Research: sources/linux/drivers/iio/accel/bmi088-accel.h

## Purpose

This header defines the public contract between BMI088 accelerometer bus wrappers and the shared core. It lists supported Bosch device variants and declares exported core probe, remove, PM, and regmap symbols.

## Important APIs/Data Structures

`enum bmi_device_type` identifies `BOSCH_BMI085`, `BOSCH_BMI088`, `BOSCH_BMI090L`, and `BOSCH_UNKNOWN`. The header declares `bmi088_regmap_conf`, `bmi088_accel_pm_ops`, `bmi088_accel_core_probe()`, and `bmi088_accel_core_remove()`.

## Control Flow

I2C and SPI wrappers include this header, create an appropriate regmap, map bus IDs to `enum bmi_device_type`, and call `bmi088_accel_core_probe()`. Removal calls `bmi088_accel_core_remove()` and PM callbacks are routed to `bmi088_accel_pm_ops`.

## Dependencies

The header depends on Linux PM, regmap, and type definitions, plus a forward declaration for `struct device`. It intentionally hides the core private data structures from bus drivers.

## Integration Points

The shared symbols are exported from `bmi088-accel-core.c` in the `IIO_BMI088` namespace. Both transport files import that namespace and use this header as their single compile-time interface.

## Risks

The type enum is used as an index into the core chip-info table, so new values must remain synchronized with core table ordering. The `BOSCH_UNKNOWN` sentinel is rejected by chip init and should not be passed by wrappers for known devices.

## Test/Build Signals

Build signals are successful compilation of `bmi088-accel-core.c`, `bmi088-accel-i2c.c`, and `bmi088-accel-spi.c` together. Adding a new device variant requires checking the enum, match tables, and core chip-info table as one change.
