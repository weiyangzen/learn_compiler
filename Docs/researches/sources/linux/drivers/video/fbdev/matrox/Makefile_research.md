# Research: sources/linux/drivers/video/fbdev/matrox/Makefile

## Purpose
This Makefile selects which Matrox fbdev objects are built for each Kconfig option. It composes the core Matrox framebuffer driver, optional I2C support, optional MAVEN TV-output support, and G-series dual-head/G450 support.

## Important APIs and Data Structures
The key build variables are `my-obj-$(CONFIG_FB_MATROX_G)`, `obj-$(CONFIG_FB_MATROX)`, `obj-$(CONFIG_FB_MATROX_I2C)`, and `obj-$(CONFIG_FB_MATROX_MAVEN)`. `my-obj-y` contributes G-series-only objects to the core `CONFIG_FB_MATROX` object list.

## Control Flow
There is no runtime flow. At build time, enabling `CONFIG_FB_MATROX_G` adds `g450_pll.o`, `matroxfb_g450.o`, and `matroxfb_crtc2.o` to the helper list. Enabling `CONFIG_FB_MATROX` builds the base, acceleration, DAC1064, Ti3026, misc, and any selected G-series objects. I2C and MAVEN options build their modules separately.

## Dependencies
The Makefile depends on Linux kbuild semantics and Kconfig symbols. Among the listed files, it directly references `g450_pll.o`, `matroxfb_crtc2.o`, `i2c-matroxfb.o`, `matroxfb_base.o`, `matroxfb_accel.o`, `matroxfb_DAC1064.o`, and `matroxfb_Ti3026.o`.

## Integration Points
The object grouping mirrors runtime extension points in `matroxfb_base.c`: optional modules register `struct matroxfb_driver` instances, while DAC and acceleration files supply symbols used by the base driver. `matroxfb_crtc2.o` can be linked either through G-series core support or MAVEN support.

## Risks
Because `matroxfb_crtc2.o` appears in both G-series and MAVEN-related selections, build configurations must avoid duplicate-link surprises through kbuild object de-duplication. Core `CONFIG_FB_MATROX` always includes both DAC1064 and Ti3026 objects, so their internal `#ifdef` guards must keep unsupported chip code inert. Missing an object here would surface as unresolved Matrox switch, PLL, or driver-registration symbols.

## Test and Build Signals
Build matrix checks should cover plain `CONFIG_FB_MATROX`, Millennium, Mystique/G, `CONFIG_FB_MATROX_G`, `CONFIG_FB_MATROX_I2C`, and `CONFIG_FB_MATROX_MAVEN` combinations. Expected signals are no duplicate object warnings and no unresolved exports for `matrox_millennium`, `matrox_G100`, `matrox_mystique`, G450 PLL helpers, or Matrox subdriver registration.
