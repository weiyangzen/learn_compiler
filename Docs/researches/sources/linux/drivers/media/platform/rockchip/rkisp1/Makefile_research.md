# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/Makefile

## Purpose
This Makefile assembles the RKISP1 driver object and wires it to the `VIDEO_ROCKCHIP_ISP1` Kconfig symbol.

## Important APIs/data structures
The aggregate object is `rockchip-isp1.o`, with core object list assigned to `rockchip-isp1-y`. The listed objects include capture, common, CSI, device, ISP, resizer, stats, and params modules. `rockchip-isp1-$(CONFIG_DEBUG_FS)` conditionally adds `rkisp1-debug.o`.

## Control flow
Make has no runtime control flow, but build flow is conditional: if `CONFIG_VIDEO_ROCKCHIP_ISP1` is enabled, `rockchip-isp1.o` is linked from the constituent objects; if `CONFIG_DEBUG_FS` is enabled, debugfs support is included.

## Dependencies
The Makefile depends on Kbuild variables and the Kconfig symbol. It references additional RKISP1 source files beyond this work item (`rkisp1-resizer.c`, `rkisp1-stats.c`, `rkisp1-params.c`) as required link members.

## Integration points
`rkisp1-common.h` declares APIs implemented across the object list. `rkisp1-debug.c` is optional and guarded by `CONFIG_DEBUG_FS`; the common header provides inline no-op declarations when debugfs is disabled.

## Risks
Any missing object in the aggregate list would surface as unresolved symbols from `rkisp1-common.h` declarations. Optional debugfs code must remain free of mandatory references when `CONFIG_DEBUG_FS` is off. Since the listed subset omits resizer/stats/params implementation files, full behavior cannot be validated from this work item alone.

## Test/build signals
Build tests should cover `VIDEO_ROCKCHIP_ISP1=m/y` with `CONFIG_DEBUG_FS=y/n`. Link success confirms object list coverage for cross-file symbols.
