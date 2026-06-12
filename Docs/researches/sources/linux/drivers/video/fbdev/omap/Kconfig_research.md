# Research: sources/linux/drivers/video/fbdev/omap/Kconfig

## Purpose
This Kconfig file defines the configuration surface for the OMAP1 fbdev driver and its optional LCD-controller features. It lets kernel builders enable the base OMAP framebuffer, external LCD controller support, Epson HWA742 support, manual update mode, MIPI DBI-C/DCS LCD support, and DMA priority tuning.

## Important APIs/Data Structures
The configuration symbols are `FB_OMAP`, `FB_OMAP_LCDC_EXTERNAL`, `FB_OMAP_LCDC_HWA742`, `FB_OMAP_MANUAL_UPDATE`, `FB_OMAP_LCD_MIPID`, and `FB_OMAP_DMA_TUNE`. `FB_OMAP` is a tristate depending on `FB` and either `ARCH_OMAP1` or ARM compile testing, and it selects `FB_IOMEM_HELPERS`.

## Control Flow
Kconfig presents `FB_OMAP` first; the remaining booleans are only available when their dependency expressions are satisfied. External-controller options depend on the base driver, HWA742 and manual update depend on external LCDC support, MIPID additionally depends on `SPI_MASTER`, and DMA tuning depends on the base driver.

## Dependencies
The file depends on the broader fbdev Kconfig namespace, OMAP1 architecture selection or ARM compile-test support, SPI master support for MIPID displays, and the IOMEM helper selection required by the driver.

## Integration Points
The symbols feed the sibling OMAP Makefile, deciding which objects are built into `omapfb.o` and which panel/controller support files are included. They also gate driver code through preprocessor configuration in the OMAP fbdev source set.

## Risks
Because the base driver supports `COMPILE_TEST` on ARM, build-only configurations may include code for hardware that cannot run on the build platform. The help text focuses on older OMAP1 display paths, so stale selections can enable untested combinations of external LCD controller, manual update, and DMA tuning.

## Test/Build Signals
Build matrix signals should include `FB_OMAP` disabled, built-in, and module, plus combinations of external LCDC, HWA742, MIPID with SPI, and DMA tuning. Runtime validation is outside this file but should correspond to the enabled hardware path and selected Makefile objects.
