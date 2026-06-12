# Research: sources/linux/drivers/iio/cdc/Kconfig

## Purpose
This Kconfig menu defines build options for IIO capacitance-to-digital converter drivers in this subset: AD7150-family and AD7745/AD7746/AD7747 devices.

## Important APIs/data structures
The symbols are `AD7150` and `AD7746`, both tristate and both dependent on `I2C`. Help text documents module names `ad7150` and `ad7746`.

## Control flow
There is no runtime flow. Selecting one of these symbols controls whether the corresponding I2C CDC driver is built.

## Dependencies
Both drivers depend on I2C and the broader IIO core. No buffer or trigger helpers are selected here because these CDC drivers expose direct sysfs-style access and events/calibration rather than buffered streaming.

## Integration points
The menu sits under "Capacitance to digital converters" and feeds the CDC Makefile object mappings.

## Risks
Missing I2C dependency would allow invalid builds. Help text and module names should stay synchronized with Makefile object names.

## Test/build signals
Build with `CONFIG_AD7150=m/y` and `CONFIG_AD7746=m/y` to confirm the expected modules compile and appear under the CDC menu.
