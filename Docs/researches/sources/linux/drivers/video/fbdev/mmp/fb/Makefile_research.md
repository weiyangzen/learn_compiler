# Research: sources/linux/drivers/video/fbdev/mmp/fb/Makefile

## Purpose

The MMP framebuffer Makefile builds the Marvell MMP fbdev frontend.

## Important APIs/Data Structures

It adds `mmpfb.o` to the build when `CONFIG_MMP_FB` is enabled.

## Control Flow

There is no runtime flow. Kbuild conditionally compiles the framebuffer driver object.

## Dependencies

The Makefile depends on the `CONFIG_MMP_FB` symbol defined in `mmp/fb/Kconfig`.

## Integration Points

It connects the `mmpfb.c` buffer driver to the broader MMP display build selected by the parent Makefile.

## Risks

No feature subobjects are split here, so all MMP fbdev frontend behavior is compiled as one unit. Runtime success still requires platform data and registered MMP paths.

## Test/Build Signals

Build signal is the presence of `mmpfb.o` when `CONFIG_MMP_FB` is set and its absence otherwise. Runtime signals are covered by `mmpfb.c` probe behavior.
