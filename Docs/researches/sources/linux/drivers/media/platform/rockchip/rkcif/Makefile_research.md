# Research: sources/linux/drivers/media/platform/rockchip/rkcif/Makefile

## Purpose
This Makefile defines the object list for the Rockchip CIF capture driver.

## Important APIs/Data Structures
`obj-$(CONFIG_VIDEO_ROCKCHIP_CIF)` emits `rockchip-cif.o`. The composite object includes `rkcif-capture-dvp.o`, `rkcif-capture-mipi.o`, `rkcif-dev.o`, `rkcif-interface.o`, and `rkcif-stream.o`.

## Control Flow
At build time, kbuild compiles and links the listed RKCIF implementation objects into one driver object when `CONFIG_VIDEO_ROCKCHIP_CIF` is enabled.

## Dependencies
It depends on the Kconfig symbol from `rkcif/Kconfig` and kbuild multi-object support. The implementation files referenced here are outside the work item, so this report only covers build integration.

## Integration Points
The top-level Rockchip Makefile recurses into `rkcif/`. This Makefile connects the CIF capture paths for DVP and MIPI, core device handling, interface handling, and stream handling into one module/built-in driver.

## Risks
Missing or stale object names break driver linking. Splitting feature objects incorrectly could omit support for a capture interface while still building the driver.

## Test/Build Signals
Build with `CONFIG_VIDEO_ROCKCHIP_CIF=y` or `m` and confirm all listed objects compile and link into `rockchip-cif.o` with no unresolved symbols.
