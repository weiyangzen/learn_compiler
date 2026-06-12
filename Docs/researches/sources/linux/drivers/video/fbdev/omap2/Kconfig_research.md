# Research: sources/linux/drivers/video/fbdev/omap2/Kconfig

## Purpose
This Kconfig file gates the OMAP2+ framebuffer configuration subtree. It only exposes the OMAP2 fbdev options when device tree is enabled and the build targets OMAP2+ or compile-test coverage.

## Important APIs/Data Structures
The file defines no symbols directly. Its key construct is the conditional `if OF && (ARCH_OMAP2PLUS || COMPILE_TEST)` block and the `source "drivers/video/fbdev/omap2/omapfb/Kconfig"` inclusion.

## Control Flow
Kconfig evaluation enters this file from a higher-level fbdev menu, checks the architecture/compile-test condition, and then includes the OMAP2 OMAPFB menu only when valid. If the condition is false, none of the nested OMAP2 fbdev symbols are visible.

## Dependencies
It depends on Kconfig symbols `OF`, `ARCH_OMAP2PLUS`, and `COMPILE_TEST`. The sourced subtree defines the actual framebuffer, DSS, panel, connector, and encoder symbols.

## Integration Points
This file is the top-level bridge from the Linux fbdev Kconfig tree into the OMAP2-specific `omapfb` subtree. It controls whether `omap2/Makefile` objects can be selected by configuration.

## Risks
The broad `COMPILE_TEST` path allows building drivers outside real OMAP2+ systems, so individual files still need dependency declarations for GPIO, SPI, I2C, backlight, and DRM conflicts. If `OF` is disabled, even platform-code users cannot select this subtree.

## Test/Build Signals
The main signal is whether `FB_OMAP2` and its panel/encoder options appear in configuration. Compile-test builds should enter this subtree only with `OF=y`.
