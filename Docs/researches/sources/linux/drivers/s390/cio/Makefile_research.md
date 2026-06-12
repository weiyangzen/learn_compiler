# Research: sources/linux/drivers/s390/cio/Makefile

## Purpose
This Makefile defines how the s390 common I/O subsystem objects are built. It selects always-built core CIO objects, groups multi-object modules, and conditionally includes optional subdrivers such as ccwgroup, QDIO, VFIO-CCW, CHSC subchannels, EADM subchannels, SCM bus, and CIO injection.

## Important APIs/Data Structures
There are no C APIs or data structures. Important build variables include `CFLAGS_trace.o`, `CFLAGS_vfio_ccw_trace.o`, `obj-y`, `obj-$(CONFIG_*)`, `ccw_device-objs`, `qdio-objs`, and `vfio_ccw-objs`.

## Control Flow
The build flow always compiles the base CIO objects including `airq.o`, `blacklist.o`, `cio.o`, `css.o`, `ccwreq.o`, tracing, low-level I/O assembly, debugfs, the composed `ccw_device.o`, and `cmf.o`. Kconfig symbols add optional object groups. Trace-related objects receive `-I$(src)` so generated trace headers can include local `trace.h`.

## Dependencies
This file depends on Kbuild semantics and Kconfig symbols such as `CONFIG_CHSC_SCH`, `CONFIG_EADM_SCH`, `CONFIG_SCM_BUS`, `CONFIG_CCWGROUP`, `CONFIG_QDIO`, `CONFIG_VFIO_CCW`, and `CONFIG_CIO_INJECT`.

## Integration Points
The listed CIO source files are linked into the s390 kernel build through this Makefile. `ccwgroup.c` appears only under `CONFIG_CCWGROUP`, while `airq.c`, `blacklist.c`, and `ccwreq.c` are part of the always-built CIO core.

## Risks
Object ordering and grouping affect link availability for exported symbols and init ordering. Missing `-I$(src)` on trace users can break builds involving generated trace headers. Moving an object from `obj-y` to conditional build can remove APIs required by other always-built s390 components.

## Test/Build Signals
Build signals are direct: s390 CIO builds should compile all unconditional objects, conditionally compile selected object groups under their Kconfig symbols, and resolve composed object lists for `ccw_device.o`, `qdio.o`, and `vfio_ccw.o`.
