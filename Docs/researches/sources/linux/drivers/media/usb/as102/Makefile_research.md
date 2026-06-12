# Research: sources/linux/drivers/media/usb/as102/Makefile

## Purpose
This Makefile describes how the AS102 DVB USB driver is assembled. It groups the transport, firmware, command, stream, and configuration source files into one composite object.

## Important APIs/data structures
The key build variable is `dvb-as102-objs`, which lists `as102_drv.o`, `as102_fw.o`, `as10x_cmd.o`, `as10x_cmd_stream.o`, `as102_usb_drv.o`, and `as10x_cmd_cfg.o`. `obj-$(CONFIG_DVB_AS102)` binds that object list to the Kconfig option. `ccflags-y` adds the DVB frontend include path.

## Control flow
When `CONFIG_DVB_AS102` is enabled, Kbuild compiles each listed object, links them into `dvb-as102.o`, and then either links it built-in or emits a module depending on the tristate value.

## Dependencies
The explicit include path points to `drivers/media/dvb-frontends`, which is needed for headers such as `as102_fe.h` and related AS102 frontend definitions referenced by `as102_drv.c`.

## Integration points
The Makefile integrates with the parent media USB build through the `CONFIG_DVB_AS102` object assignment. It also defines the composition boundary: files in this directory form one module and share symbols such as `as102_usb_driver`, `dual_tuner`, and command helpers.

## Risks
Omitting a command or transport object would produce unresolved symbols at link time. Adding include paths or source files casually can hide layering problems with the frontend code outside this subset.

## Test/build signals
The strongest signal is a successful `CONFIG_DVB_AS102=m` build that creates a single `dvb-as102.ko` containing all listed objects and no unresolved references to AS10x command, firmware, or USB transport helpers.
