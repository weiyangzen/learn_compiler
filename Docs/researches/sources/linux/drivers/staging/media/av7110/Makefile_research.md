# Research: sources/linux/drivers/staging/media/av7110/Makefile

## Purpose
This Makefile assembles the AV7110 staging DVB driver objects and configures include paths for its legacy frontend and SAA7146 dependencies.

## Important APIs/Data Structures
`dvb-ttpci-objs` combines `av7110_hw.o`, `av7110_v4l.o`, `av7110_av.o`, `av7110_ca.o`, `av7110.o`, `av7110_ipack.o`, and `dvb_filter.o`. `av7110_ir.o` is conditionally appended for `CONFIG_DVB_AV7110_IR`. `obj-$(CONFIG_DVB_AV7110)` builds `dvb-ttpci.o`; `obj-$(CONFIG_DVB_SP8870)` builds `sp8870.o`.

## Control Flow
The kernel build system evaluates config symbols, composes the multi-object module, and adds include directories for DVB frontends, tuners, TTPci PCI media, and common media code.

## Dependencies
It depends on Kbuild, the Kconfig symbols in the same directory, and headers outside the staging directory through `ccflags-y`.

## Integration Points
This file links the source files in the AV7110 work item into one module, making cross-file symbols such as firmware commands, A/V operations, CA handlers, and demux callbacks available together.

## Risks
Missing an object from `dvb-ttpci-objs` can cause unresolved symbols or absent functionality. Include-path reliance reflects the driver's staging/legacy layout and can break if media headers move.

## Test and Build Signals
Build signals include `dvb-ttpci.o` linking cleanly with or without IR support and `sp8870.o` building when selected. Runtime behavior is enabled only if the resulting module loads with its firmware.
