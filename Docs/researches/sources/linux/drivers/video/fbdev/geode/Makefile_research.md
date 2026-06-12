# Research: sources/linux/drivers/video/fbdev/geode/Makefile

## Purpose
`geode/Makefile` maps Geode framebuffer Kconfig symbols to driver modules and defines the object composition for GX1, GX, and LX framebuffer drivers.

## Important APIs/Data Structures
The top-level object rules are `obj-$(CONFIG_FB_GEODE_GX1) += gx1fb.o`, `obj-$(CONFIG_FB_GEODE_GX) += gxfb.o`, and `obj-$(CONFIG_FB_GEODE_LX) += lxfb.o`.

Composite object lists are `gx1fb-objs := gx1fb_core.o display_gx1.o video_cs5530.o`, `gxfb-objs := gxfb_core.o display_gx.o video_gx.o suspend_gx.o`, and `lxfb-objs := lxfb_core.o lxfb_ops.o`.

## Control Flow
Kbuild evaluates the `obj-*` lines based on configuration. For enabled composite modules, it links the named `*-objs` members into the final driver object or module.

## Dependencies
This Makefile depends on the symbols defined in `geode/Kconfig` and on the source files present in the same directory. It assumes Kbuild's composite object naming convention.

## Integration Points
The file connects configuration selections to actual driver builds. `display_gx.c` is included only as part of `gxfb.o`, while `display_gx1.c` is included only as part of `gx1fb.o`.

## Risks
An object-list mismatch would produce link failures or missing operations at runtime. The split between core, display, video, and suspend files means symbol ownership must remain consistent across each composite object.

## Test/Build Signals
Build validation is direct: enabling each Geode driver should compile and link the listed object set into `gx1fb`, `gxfb`, or `lxfb`. Disabling a symbol should omit its composite object.
