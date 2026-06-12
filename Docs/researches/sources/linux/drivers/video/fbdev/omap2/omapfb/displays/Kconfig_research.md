# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/Kconfig

## Purpose
This file defines Kconfig entries for OMAP2 OMAPFB panel, connector, and encoder drivers. It is a menu under `FB_OMAP2_DSS`.

## Important APIs/Data Structures
Symbols include encoder options for OPA362, TFP410, and TPD12S015; connector options for DVI, HDMI, and analog TV; generic DPI and DSI command-mode panels; and several specific SPI/DPI panels. Dependencies include I2C for DVI, SPI for SPI panels, `BACKLIGHT_CLASS_DEVICE` for DSI and some panels, and DRM-panel conflict exclusions.

## Control Flow
Kconfig exposes the menu only when `FB_OMAP2_DSS` is enabled. Individual tristate symbols determine which display files the display Makefile compiles. Some symbols are blocked if an equivalent DRM panel driver is enabled.

## Dependencies
The file depends on OMAPFB DSS support and per-driver subsystem symbols such as SPI, I2C, and BACKLIGHT. It also coordinates with DRM panel symbols to avoid duplicate ownership of the same hardware.

## Integration Points
Each symbol maps directly to an object rule in `displays/Makefile`. The C files register `omap_dss_device` displays or outputs that plug into the OMAPDSS fbdev pipeline.

## Risks
Many entries have minimal dependencies and rely on OF/device-tree probing in code. Compile-test builds can expose missing include or API updates. DRM conflict guards exist for some panels but not for all connector/encoder combinations.

## Test/Build Signals
Configuration tests should verify each listed symbol appears under the OMAPFB Panel and Encoder Drivers menu. Build tests can select each tristate and confirm the corresponding object in `displays/Makefile` compiles.
