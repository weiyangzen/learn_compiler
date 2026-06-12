# Research: sources/linux/fs/befs/Kconfig

## Purpose
This file defines kernel configuration options for the BeOS File System driver. It exposes read-only BeFS support and an optional debug mode.

## Important APIs/Data Structures
The options are `CONFIG_BEFS_FS` and `CONFIG_BEFS_DEBUG`. `BEFS_FS` is tristate, depends on `BLOCK`, and selects `BUFFER_HEAD` and `NLS`; `BEFS_DEBUG` is a bool depending on `BEFS_FS`.

## Control Flow
Kconfig selection controls whether BeFS is omitted, built in, or built as the `befs` module. Enabling debug permits runtime debug output through code compiled with `CONFIG_BEFS_DEBUG`.

## Dependencies
The file declares dependency on block-device support and selects buffer-head and native language support infrastructure because the driver reads block buffers and performs charset conversion.

## Integration Points
`Makefile` consumes `CONFIG_BEFS_FS` to build `befs.o`, and `ccflags-$(CONFIG_BEFS_DEBUG)` adds the compile-time debug define. Runtime mount options in `linuxvfs.c` include `debug` and `iocharset`, matching this configuration surface.

## Risks
Users may expect full BeFS feature support, but the help explicitly describes read-only support and missing arbitrary attribute/index exposure. Debug support has compile-time and mount-time components; enabling only one is insufficient for debug output.

## Test/Build Signals
Build signals are `CONFIG_BEFS_FS=m/y` producing a BeFS driver and `CONFIG_BEFS_DEBUG=y` enabling debug calls. Menu help states the module name should be `befs`.
