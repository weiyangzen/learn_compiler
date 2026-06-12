# Research: sources/linux/drivers/video/fbdev/kyro/Makefile

## Purpose

This Makefile describes how the Kyro/STG4000 framebuffer driver is built by Kbuild. It groups the hardware helper objects and fbdev front end into one module/object named `kyrofb`.

## Important APIs/Data Structures

- `obj-$(CONFIG_FB_KYRO) += kyrofb.o` enables the driver when the framebuffer Kyro configuration option is set.
- `kyrofb-objs` lists the object files linked into `kyrofb.o`: `STG4000Ramdac.o`, `STG4000VTG.o`, `STG4000OverlayDevice.o`, `STG4000InitDevice.o`, and `fbdev.o`.

## Control Flow

The file has no runtime control flow. Its build-time control is the `CONFIG_FB_KYRO` conditional. When enabled, Kbuild compiles the listed C files and links them into the Kyro framebuffer driver unit.

## Dependencies

The build list assumes each helper file provides symbols declared by `STG4000Interface.h` and consumed by `fbdev.c`. Object order is not used for C execution order, but all listed objects are required to satisfy link-time references from the fbdev front end.

## Integration Points

This Makefile integrates the Kyro driver into the Linux fbdev Kbuild tree. `fbdev.c` provides module init/exit and PCI registration; the other objects provide RAMDAC, VTG, overlay, and PLL/SDRAM programming helpers.

## Risks

Omitting one helper object would produce unresolved symbols for mode setting, overlay ioctls, or core PLL setup. Adding unrelated objects here would expand the driver link surface. The object list also documents the intended modular boundaries; changing it can obscure which file owns each hardware function.

## Test/Build Signals

The primary signal is a successful `CONFIG_FB_KYRO` build with one `kyrofb` object or module. Link success confirms all helper declarations in `STG4000Interface.h` have definitions. Runtime probe depends on `fbdev.o` being present in the linked object.
