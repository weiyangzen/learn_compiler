# Research: sources/linux/drivers/gpu/drm/sitronix/Kconfig

## Purpose
Defines build-time configuration entries for Sitronix DRM display controller drivers: ST7567/ST7571, ST7586, ST7715R/ST7735R, and ST7920.

## Important APIs/data structures
The relevant symbols are `DRM_ST7571`, `DRM_ST7571_I2C`, `DRM_ST7571_SPI`, `DRM_ST7586`, `DRM_ST7735R`, and `DRM_ST7920`. They express transport split, dependencies, and selected DRM helper libraries.

## Control flow
Kconfig selection enables the core objects and optional bus transport modules. ST7571 is split into core plus I2C/SPI modules, while ST7586, ST7735R, and ST7920 are direct SPI drivers.

## Dependencies
Common dependencies include DRM, SPI or I2C, MMU for shmem-backed drivers, KMS helpers, GEM helpers, MIPI DBI for ST7586/ST7735R, REGMAP for bus access, and BACKLIGHT where needed.

## Integration points
This file feeds the local Sitronix `Makefile` and higher-level DRM Kconfig menus. Its help text also documents module names for users.

## Risks
Selecting a transport without the core is prevented by dependencies, but platform DT bindings must still match the selected driver. ST7571 help text mentions ST7565 in transport entries while the code matches ST7567/ST7571.

## Test/build signals
Build validation is per-symbol module compilation: `st7571`, `st7571-i2c`, `st7571-spi`, `st7586`, `st7735r`, and `st7920`.
