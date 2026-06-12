# Research: sources/linux/drivers/gpu/drm/solomon/Kconfig

## Purpose
Defines configuration symbols for Solomon SSD13xx and compatible SINO WEALTH SH110x OLED DRM drivers.

## Important APIs/data structures
Symbols are `DRM_SSD130X`, `DRM_SSD130X_I2C`, and `DRM_SSD130X_SPI`. The core symbol selects backlight, DRM client selection, shmem GEM helpers, and KMS helpers; transports select I2C or SPI regmap support.

## Control flow
Users enable the shared core plus at least one transport. Kbuild then compiles the matching objects listed in the adjacent Makefile.

## Dependencies
Requires DRM and MMU for the core, I2C for the I2C transport, and SPI for the SPI transport.

## Integration points
Controls compilation of `ssd130x.c`, `ssd130x-i2c.c`, and `ssd130x-spi.c`. The help text documents supported controller families and module names.

## Risks
The core alone is not enough for hardware probing; a bus transport must also be enabled. SPI supports SSD1331 in this source set, while I2C match coverage is limited to monochrome/grayscale families.

## Test/build signals
Build validation is successful compilation of the selected modules and resolution of `DRM_SSD130X` namespace imports in bus drivers.
