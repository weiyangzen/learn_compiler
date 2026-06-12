# Research: sources/linux/drivers/media/usb/gspca/gl860/Makefile

## Purpose
This Makefile builds the GL860 gspca subdriver module from one shared core and four sensor-specific implementation files.

## Important APIs/Data Structures
The relevant Kbuild variables are `obj-$(CONFIG_USB_GL860)`, `gspca_gl860-objs`, and `ccflags-y`. The composite object contains `gl860.o`, `gl860-mi1320.o`, `gl860-ov2640.o`, `gl860-ov9655.o`, and `gl860-mi2020.o`.

## Control Flow
There is no runtime control flow. During Kbuild, `CONFIG_USB_GL860` decides whether the composite object is linked. The object list determines which sensor support functions are available to `gl860.c`.

## Dependencies
The Makefile depends on the Kconfig symbol `USB_GL860` and on the gspca include directory. `ccflags-y += -I$(srctree)/drivers/media/usb/gspca` allows sensor files to include `gspca.h` through `gl860.h`.

## Integration Points
The composite module name matches the Kconfig help text: `gspca_gl860`. `gl860.c` references initialization functions implemented in the listed sensor files, so removing any object requires corresponding source changes.

## Risks
The object list is tightly coupled to declarations in `gl860.h` and dispatch in `gl860.c`. Missing one sensor object would cause unresolved symbols, while stale objects could increase module size or expose dead code. Include path changes in the parent gspca tree can break this local build.

## Test/Build Signals
Build validation should enable `CONFIG_USB_GL860=m` and confirm all five objects compile and link into `gspca_gl860.ko`. A useful negative signal is any unresolved reference to `mi1320_init_settings`, `mi2020_init_settings`, `ov2640_init_settings`, or `ov9655_init_settings`.
