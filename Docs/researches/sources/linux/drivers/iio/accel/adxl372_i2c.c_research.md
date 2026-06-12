# Research: sources/linux/drivers/iio/accel/adxl372_i2c.c

## Purpose
This is the I2C transport wrapper for ADXL371/ADXL372. It initializes an I2C regmap, performs an I2C revision warning check, and delegates to the shared core.

## Important APIs/data structures
`adxl372_regmap_config` defines 8-bit registers/values and uses `adxl372_readable_noinc_reg()` for FIFO reads. The I2C and OF match tables attach either `adxl371_chip_info` or `adxl372_chip_info`.

## Control flow
Probe retrieves match data, initializes the I2C regmap, reads `ADXL372_REVID`, warns when revision is older than 3 because of an I2C bus bug, and calls `adxl372_probe()` with `client->irq` and the selected chip info.

## Dependencies
The file depends on Linux I2C, regmap, module/device tables, and `adxl372.h`. It imports namespace `IIO_ADXL372`.

## Integration points
Matching supports `"adxl371"`, `"adxl372"`, `"adi,adxl371"`, and `"adi,adxl372"`. The wrapper provides the core with the bus regmap and variant metadata while reusing the core FIFO no-increment policy.

## Risks
If match data is missing, the core will receive an invalid chip-info pointer. The revision warning is informational and does not prevent use on affected silicon. FIFO behavior depends on regmap accepting no-increment reads of the FIFO register.

## Test/build signals
Build signals include namespace import and matching table correctness. Runtime signals are regmap init, revision read, core probe success, and correct ADXL371/ADXL372 variant behavior through IIO.
