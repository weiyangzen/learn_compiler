# Research: sources/linux/drivers/net/can/usb/Makefile

## Purpose
`drivers/net/can/usb/Makefile` maps USB CAN Kconfig symbols to the object files and subdirectories that implement each USB CAN driver family.

## Important APIs/data structures
The file uses standard kernel kbuild `obj-$(CONFIG_...) += ...` assignments. Targets include single-object modules such as `usb_8dev.o`, `ems_usb.o`, `esd_usb.o`, `f81604.o`, `gs_usb.o`, `mcba_usb.o`, `nct6694_canfd.o`, and `ucan.o`, plus subdirectory targets `etas_es58x/`, `kvaser_usb/`, and `peak_usb/`.

## Control flow
There is no runtime control flow. During the kernel build, kbuild expands each enabled configuration symbol and descends into subdirectories or compiles objects accordingly.

## Dependencies
The Makefile depends on symbols defined in `drivers/net/can/usb/Kconfig`. It also depends on child Makefiles in enabled subdirectories for multi-file driver families.

## Integration points
This file is included by the parent CAN networking build. It is the build bridge from Kconfig choices to concrete USB CAN driver artifacts.

## Risks
If a Kconfig symbol is renamed without updating this file, the driver will silently stop building. If an object name or subdirectory target is wrong, kbuild will fail or produce a module name that disagrees with Kconfig help text.

## Test/build signals
Build signals include successful compilation for each enabled `CONFIG_CAN_*_USB` symbol and expected module artifacts. A quick static check is that every symbol in this Makefile has a matching Kconfig entry in the same directory.
