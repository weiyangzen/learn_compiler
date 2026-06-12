# Research: sources/linux/drivers/media/pci/zoran/Makefile

## Purpose
This Makefile defines how the Zoran media PCI driver is linked into the `zr36067` module and how optional codec object files are included based on Kconfig symbols.

## Important APIs/Data Structures
The central build variable is `zr36067-objs`, which always includes `zoran_device.o`, `zoran_driver.o`, `zoran_card.o`, and `videocodec.o`. `obj-$(CONFIG_VIDEO_ZORAN)` adds the aggregate `zr36067.o` target. Conditional additions are `zr36067-$(CONFIG_VIDEO_ZORAN_DC30) += zr36050.o zr36016.o` and `zr36067-$(CONFIG_VIDEO_ZORAN_ZR36060) += zr36060.o`.

## Control Flow
There is no runtime flow. At build time, Kbuild combines the base objects and optional codec objects into a single module or built-in object depending on `CONFIG_VIDEO_ZORAN`.

## Dependencies
This file depends on the Kconfig symbols defined in `Kconfig`. The object composition must match direct function calls in `zoran_card.c`, where `videocodec_init()` invokes `zr36050_init_module()`, `zr36016_init_module()`, or `zr36060_init_module()` under matching configuration guards.

## Integration Points
The base objects provide PCI probe/remove, V4L2/VB2 operations, hardware register programming, and the internal videocodec registry. The optional codec objects register codec templates with `videocodec_register()` so `zoran_probe()` can attach the card's declared codec and VFE.

## Risks
If Kconfig enables a board type but the corresponding object is omitted, links fail or runtime codec attach cannot work. The module name advertised by Kconfig, `zr36067`, is defined here through the aggregate target.

## Test/Build Signals
Build matrix checks should cover `VIDEO_ZORAN` alone, `VIDEO_ZORAN_DC30`, and `VIDEO_ZORAN_ZR36060`. Successful linking confirms that optional codec init/cleanup symbols are present when referenced.
