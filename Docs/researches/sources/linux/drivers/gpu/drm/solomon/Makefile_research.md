# Research: sources/linux/drivers/gpu/drm/solomon/Makefile

## Purpose
Maps Solomon SSD130x Kconfig symbols to Kbuild object files.

## Important APIs/data structures
Uses `obj-$(CONFIG_DRM_SSD130X)`, `obj-$(CONFIG_DRM_SSD130X_I2C)`, and `obj-$(CONFIG_DRM_SSD130X_SPI)`.

## Control flow
The core object is built when `DRM_SSD130X` is enabled, and bus shims are built only when their transport symbols are enabled.

## Dependencies
Depends on Kconfig symbol values and kernel module/build infrastructure.

## Integration points
Connects the Kconfig selections to `ssd130x.o`, `ssd130x-i2c.o`, and `ssd130x-spi.o`.

## Risks
The build split requires exported core symbols and namespace imports to remain synchronized. Enabling a transport without the core is prevented in Kconfig.

## Test/build signals
Successful full or directory-scoped kernel builds with I2C/SPI configs validate this file.
