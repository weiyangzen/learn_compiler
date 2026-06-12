# Research: sources/linux/drivers/video/fbdev/sis/Makefile

## Purpose
This Makefile defines how the SiS fbdev driver is built under the fbdev subsystem. It produces the composite `sisfb` object when `CONFIG_FB_SIS` is enabled.

## Important APIs/data structures
The Kbuild rule `obj-$(CONFIG_FB_SIS) += sisfb.o` selects the driver object. `sisfb-objs := sis_main.o sis_accel.o init.o init301.o initextlfb.o` lists the implementation objects linked into that composite target.

## Control flow
There is no runtime control flow. At build time, Kbuild includes this directory from the parent fbdev Makefile when SiS framebuffer support is selected, then links the listed objects into `sisfb.o` as either built-in code or a module depending on `CONFIG_FB_SIS`.

## Dependencies
The file depends on the `CONFIG_FB_SIS` Kconfig symbol and on the sibling source files `sis_main.c`, `sis_accel.c`, `init.c`, `init301.c`, and `initextlfb.c` existing and compiling together. The table headers in this directory are not listed as objects because they are included by those implementation files.

## Integration points
The parent `drivers/video/fbdev/Makefile` enters this subdirectory with `obj-$(CONFIG_FB_SIS) += sis/`. This Makefile then groups the main driver, acceleration support, core initialization, 301 bridge initialization, and external LFB initialization into the single SiS fbdev driver artifact.

## Risks
Object ordering can matter if init sections, exported static data references, or link-time symbol resolution assumptions change. Adding a new C file that supplies required symbols without updating `sisfb-objs` would compile in isolation but fail when `CONFIG_FB_SIS` is built. Because table headers are included indirectly, missing include dependencies may surface only as compilation failures in the implementation objects.

## Test/build signals
The main signal is a successful kernel build with `CONFIG_FB_SIS=y` and `CONFIG_FB_SIS=m`. Expected build output includes the composite `sisfb.o` assembled from `sis_main.o`, `sis_accel.o`, `init.o`, `init301.o`, and `initextlfb.o`, with no unresolved SiS initialization or acceleration symbols.
