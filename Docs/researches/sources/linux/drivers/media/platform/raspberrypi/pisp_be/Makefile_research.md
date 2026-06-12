# Research: sources/linux/drivers/media/platform/raspberrypi/pisp_be/Makefile

## Purpose
This Makefile builds the Raspberry Pi PiSP Backend driver object when its Kconfig symbol is enabled.

## Important APIs/data structures
The build unit is `pisp-be.o`, composed from `pisp_be.o`. `obj-$(CONFIG_VIDEO_RASPBERRYPI_PISP_BE) += pisp-be.o` gates the module or built-in object on the Kconfig symbol.

## Control flow
Kbuild recurses into the directory from the parent Raspberry Pi Makefile, evaluates the config symbol, compiles `pisp_be.c` into `pisp_be.o`, and links it into `pisp-be.o` if enabled.

## Dependencies
The Makefile relies on `pisp_be.c` and on the symbol defined in the local Kconfig file. Framework dependencies are handled by Kconfig rather than by Makefile logic.

## Integration points
It connects `CONFIG_VIDEO_RASPBERRYPI_PISP_BE` to the actual driver implementation and module name documented by Kconfig.

## Risks
A mismatch between `pisp-be-objs` and the implementation filename would break compilation. Adding more source files would require updating this object list.

## Test/build signals
With `CONFIG_VIDEO_RASPBERRYPI_PISP_BE=m`, Kbuild should emit `pisp-be.ko`; with `y`, it should include `pisp-be.o` in the built-in media platform objects.
