# Research: sources/linux/drivers/net/wireless/marvell/libertas_tf/Makefile

## Purpose
The Thinfirm `Makefile` maps Kconfig symbols to the objects that make up the core and USB transport modules.

## Important APIs/data structures
`libertas_tf-objs := main.o cmd.o` defines the core module composition. `libertas_tf_usb-objs += if_usb.o` defines the USB transport object. `obj-$(CONFIG_LIBERTAS_THINFIRM)` and `obj-$(CONFIG_LIBERTAS_THINFIRM_USB)` gate module builds.

## Control flow
There is no runtime flow. Kbuild uses these assignments to compile and link module objects based on selected configuration symbols.

## Dependencies
It depends on Kbuild conventions and the Kconfig symbols defined in the adjacent `Kconfig`.

## Integration points
The file integrates `cmd.c` with Thinfirm `main.c` into the core module and builds `if_usb.c` as the USB module. The USB module depends on APIs exported or provided by the Thinfirm core.

## Risks
Object list drift can omit required source files or link transport code without required core symbols. The `+=` assignment for `libertas_tf_usb-objs` is harmless here but depends on no earlier conflicting assignment in the same file.

## Test/build signals
Build signals are successful `CONFIG_LIBERTAS_THINFIRM=m/y` and `CONFIG_LIBERTAS_THINFIRM_USB=m/y` builds, with expected modules containing `main.o cmd.o` and `if_usb.o`.
