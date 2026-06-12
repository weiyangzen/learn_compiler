# Research: sources/linux/drivers/video/fbdev/i810/Makefile

## Purpose
This Makefile defines how the Intel 810/815 fbdev driver object is assembled from core, acceleration, timing, and optional I2C source files.

## Important APIs/data structures
- `obj-$(CONFIG_FB_I810) += i810fb.o` builds the composite driver when the config option is enabled.
- `i810fb-objs := i810_main.o i810_accel.o` establishes mandatory objects.
- `CONFIG_FB_I810_GTF` selects `i810_gtf.o`; otherwise `i810_dvt.o` is used.
- `CONFIG_FB_I810_I2C` appends `i810-i2c.o`.

## Control flow
There is no runtime control flow. Build-time conditionals decide whether generated timing formula support or fixed DVT timing support is linked, and whether DDC/I2C support is part of the final `i810fb` module/built-in object.

## Dependencies
The Makefile depends on Kconfig symbols `CONFIG_FB_I810`, `CONFIG_FB_I810_GTF`, and `CONFIG_FB_I810_I2C`. Source-level dependencies include `i810_main.c`, `i810_accel.c`, either `i810_gtf.c` or `i810_dvt.c`, and optionally `i810-i2c.c`.

## Integration points
The resulting `i810fb.o` is the single object exposed to the parent fbdev build. Optional I2C support controls whether functions from `i810-i2c.c` are linked for EDID/DDC behavior.

## Risks
The timing source selection is mutually exclusive; a configuration always gets either GTF or DVT code, never both. Any new object required by the i810 driver must be added here or it will fail at link time.

## Test/build signals
Build signals are successful `i810fb.o` linkage under combinations of `CONFIG_FB_I810_GTF` and `CONFIG_FB_I810_I2C`. An undefined reference to I2C or timing functions would indicate a Makefile/config mismatch.
