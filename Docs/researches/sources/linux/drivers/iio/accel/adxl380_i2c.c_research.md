# Research: sources/linux/drivers/iio/accel/adxl380_i2c.c

## Purpose
This is the I2C transport wrapper for ADXL318/ADXL319/ADXL380/ADXL382. It initializes an I2C regmap and delegates shared IIO behavior to the ADXL380 core.

## Important APIs/data structures
`adxl380_regmap_config` configures 8-bit registers and values with FIFO no-increment readability supplied by `adxl380_readable_noinc_reg()`. I2C and OF match tables map device names/compatibles to the appropriate `adxl380_chip_info`.

## Control flow
`adxl380_i2c_probe()` gets match data, initializes a devm I2C regmap, and calls `adxl380_probe()` with the client device and selected chip data. Module setup uses `module_i2c_driver()`.

## Dependencies
The file depends on Linux I2C, regmap, module/device tables, and `adxl380.h`. It imports the `IIO_ADXL380` namespace.

## Integration points
Supported matches are `"adxl318"`, `"adxl319"`, `"adxl380"`, `"adxl382"` and OF compatibles under `"adi,..."`. The core uses the supplied regmap for all register and FIFO operations.

## Risks
Missing match data would leave the core without variant metadata. The wrapper relies on firmware providing named interrupts consumed by the core rather than passing an IRQ number directly. FIFO reads depend on the no-increment register policy.

## Test/build signals
Build signals include namespace import and correct match table references. Runtime signals are I2C regmap creation, core probe success, variant-specific attributes, interrupt configuration by the core, and working FIFO capture.
