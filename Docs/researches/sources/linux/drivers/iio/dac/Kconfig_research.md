# Research: sources/linux/drivers/iio/dac/Kconfig

## Purpose
Defines the IIO DAC driver configuration menu and the feature dependencies for DAC drivers, including all drivers listed in this work item.

## Important APIs/Data Structures
- `AD3530R`, `AD3552R_HS`, `AD3552R_LIB`, `AD3552R`, `AD5064`, `AD5360`, `AD5380`, `AD5421`, `AD5446`, `AD5446_SPI`, `AD5446_I2C`, and `AD5449` are the relevant symbols for this subset.
- Symbols declare bus dependencies such as `SPI`, `SPI_MASTER`, and `I2C`, and select helper infrastructure such as `REGMAP_SPI`, `REGMAP_I2C`, `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, and `IIO_BACKEND`.

## Control Flow
There is no runtime control flow. Kconfig uses these symbols to decide which source files and supporting framework pieces can be built.

## Dependencies
Dependencies are mostly bus and framework capabilities. AD3552R high-speed selects the shared AD3552R library and IIO backend support. AD3552R standard selects the shared library plus triggered output buffer support. AD5446 bus frontends select the AD5446 core helper symbol.

## Integration Points
The DAC Makefile consumes these symbols to build the matching object files. Driver help text documents module names and supported chips for users configuring the kernel.

## Risks
Hidden helper symbols such as `AD3552R_LIB` and `AD5446` must be selected by visible frontends, otherwise common objects are not built. Mixed I2C/SPI drivers such as AD5064 and AD5380 use dependency expressions that must avoid impossible modular combinations.

## Test/Build Signals
Build validation is Kconfig resolution across SPI-only, I2C-only, combined, and module builds. There are no runtime signals in this file.
