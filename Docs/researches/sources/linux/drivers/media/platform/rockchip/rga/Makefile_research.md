# Research: sources/linux/drivers/media/platform/rockchip/rga/Makefile

## Purpose
This Makefile defines the object composition for the Rockchip RGA V4L2 mem2mem driver.

## Important APIs/Data Structures
`rockchip-rga-objs` is composed from `rga.o`, `rga-hw.o`, and `rga-buf.o`. `obj-$(CONFIG_VIDEO_ROCKCHIP_RGA)` emits `rockchip-rga.o` when the Kconfig symbol is enabled.

## Control Flow
At build time, kbuild compiles the three implementation files and links them into one driver object. Runtime initialization comes from the module/platform-driver declarations in `rga.c`.

## Dependencies
It depends on `CONFIG_VIDEO_ROCKCHIP_RGA` from the sibling Kconfig and kbuild's multi-object module support.

## Integration Points
This file binds the userspace/V4L2 layer (`rga.c`), buffer/MMU descriptor layer (`rga-buf.c`), and hardware command layer (`rga-hw.c`) into a single driver.

## Risks
Omitting one object causes unresolved references or a driver missing queue/hardware functionality. Renaming files requires synchronized Makefile updates.

## Test/Build Signals
Building with `CONFIG_VIDEO_ROCKCHIP_RGA` should compile all three objects and link `rockchip-rga.o` with no unresolved symbols for `rga_qops`, `rga_hw_start()`, or the platform-driver entry points.
