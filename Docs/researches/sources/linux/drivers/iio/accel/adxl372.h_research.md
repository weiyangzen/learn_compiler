# Research: sources/linux/drivers/iio/accel/adxl372.h

## Purpose
This header defines the shared ADXL371/ADXL372 core interface and variant metadata used by the I2C and SPI transport drivers.

## Important APIs/data structures
`struct adxl372_chip_info` carries the variant name, sample-frequency table, bandwidth table, number of frequencies, activity/inactivity timer scale factors, maximum ODR, and FIFO support flag. The header declares exported `adxl371_chip_info`, `adxl372_chip_info`, `adxl372_probe()`, and `adxl372_readable_noinc_reg()`.

## Control flow
The header has no runtime behavior. Bus drivers choose chip info from firmware or ID tables, create a regmap, and call `adxl372_probe()`. Their regmap configs reuse `adxl372_readable_noinc_reg()` so FIFO data can be read without register auto-increment.

## Dependencies
The file expects including C files to have definitions for `struct device`, `struct regmap`, and `bool` available through their Linux headers. It exposes the `ADXL372_REVID` register constant used by the I2C wrapper.

## Integration points
The I2C wrapper uses `ADXL372_REVID` for an I2C erratum warning before shared probe. Both I2C and SPI wrappers import the core namespace and use the declared chip-info exports for device match data.

## Risks
The chip-info contract directly controls which IIO modes are exposed and how timers are converted, so incorrect metadata can create wrong sysfs behavior without compiler errors. The readable-noinc helper must match the core's FIFO register.

## Test/build signals
Build success requires all transports and the core to agree on this declaration set. Runtime signals include correct variant names, frequency tables, and FIFO availability for ADXL371 versus ADXL372.
