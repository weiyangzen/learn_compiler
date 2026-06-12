# Research: sources/linux/drivers/media/platform/ti/Kconfig

## Purpose
This Kconfig file groups Texas Instruments media platform drivers and defines build-time options for CAL, VIP, VPE, J721E CSI2RX, and helper modules. It also sources the AM437x, DaVinci, OMAP, and OMAP3 ISP subdirectory Kconfig files.

## Important APIs/Data Structures
Helper module symbols `VIDEO_TI_VPDMA`, `VIDEO_TI_SC`, and `VIDEO_TI_CSC` are tristate symbols selected by larger TI video drivers. `VIDEO_TI_CAL` enables the Camera Adaptation Layer driver and selects media controller, V4L2 subdev API, vb2 DMA-contig, and V4L2 fwnode support. `VIDEO_TI_CAL_MC` controls default media-controller-centric mode. `VIDEO_TI_VIP`, `VIDEO_TI_VPE`, `VIDEO_TI_VPE_DEBUG`, and `VIDEO_TI_J721E_CSI2RX` define other TI video blocks.

## Control Flow
Kconfig dependencies determine which Makefile objects can be built. For this work item, `VIDEO_TI_CAL` controls the `cal/` composite object and the sourced `am437x/Kconfig` defines `VIDEO_AM437X_VPFE`.

## Dependencies
The symbols depend on broad media configuration such as `VIDEO_DEV`, `V4L_PLATFORM_DRIVERS`, `V4L_MEM2MEM_DRIVERS`, `MEDIA_CONTROLLER`, and SoC architecture symbols like `SOC_DRA7XX`, `ARCH_K3`, `SOC_AM43XX`, or `COMPILE_TEST`. J721E wrapper support depends on Cadence CSI2RX and PHY support.

## Integration Points
The file is the parent entry point for TI media-platform drivers. It selects support libraries used by the C implementations and includes subdriver Kconfig files that add AM437x VPFE and other capture/display blocks into the same menu.

## Risks
The file uses a mix of `depends on` and `select`; incorrect selection can hide missing runtime prerequisites until link or probe time. The VIP stanza uses visible space indentation different from the surrounding tabs, which is stylistic rather than functional. CAL MC mode changes default userspace API behavior and needs compatibility testing.

## Test/Build Signals
Configuration tests should verify `VIDEO_TI_CAL`, `VIDEO_TI_CAL_MC`, `VIDEO_AM437X_VPFE`, and compile-test combinations. Successful menu visibility and object inclusion are the primary build signals for this file.
