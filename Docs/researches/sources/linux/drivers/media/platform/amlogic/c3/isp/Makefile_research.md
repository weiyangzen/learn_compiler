# Research: sources/linux/drivers/media/platform/amlogic/c3/isp/Makefile

## Purpose
This Makefile links the Amlogic C3 ISP driver from its component objects. It builds one final `c3-isp.o` target when `CONFIG_VIDEO_C3_ISP` is enabled.

## Important APIs/Data Structures
The key build variable is `c3-isp-objs`, containing `c3-isp-dev.o`, `c3-isp-params.o`, `c3-isp-stats.o`, `c3-isp-capture.o`, `c3-isp-core.o`, and `c3-isp-resizer.o`. `obj-$(CONFIG_VIDEO_C3_ISP)` emits the aggregate `c3-isp.o`.

## Control Flow
Kbuild links all listed component objects into one driver object if the Kconfig symbol is set. `c3-isp-capture.o` provides the capture video nodes researched here, while other objects provide device probe, metadata, core subdevice, and resizer functions referenced through `c3-isp-common.h`.

## Dependencies
The Makefile depends on the `VIDEO_C3_ISP` Kconfig symbol and on all listed source files being present. Source dependencies include V4L2, media controller, vb2 DMA-contig/vmalloc, runtime PM, and device-tree infrastructure.

## Integration Points
This file is reached through `amlogic/c3/Makefile`. It binds `c3-isp-capture.c` with common state and function declarations from `c3-isp-common.h` and the unlisted ISP implementation files.

## Risks
Removing any component object can cause unresolved references between registration, ISR, stats, params, core, resizer, and capture paths. Adding an object without updating Kconfig dependencies can create build failures under `COMPILE_TEST`.

## Test/Build Signals
`CONFIG_VIDEO_C3_ISP=y` or `m` should compile and link all six objects into `c3-isp.o`. Link errors around `c3_isp_captures_register`, `c3_isp_core_register`, `c3_isp_stats_register`, or register accessors would indicate object list drift.
