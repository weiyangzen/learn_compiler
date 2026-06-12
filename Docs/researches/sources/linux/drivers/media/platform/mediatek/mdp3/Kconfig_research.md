# Research: sources/linux/drivers/media/platform/mediatek/mdp3/Kconfig

## Purpose
Defines the `VIDEO_MEDIATEK_MDP3` kernel configuration option for the newer MediaTek MDP v3 V4L2 mem2mem driver.

## Important APIs/Data Structures
The key symbol is `VIDEO_MEDIATEK_MDP3`, a tristate option defaulting to `n`. It selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`.

## Control Flow
Kconfig has no runtime flow. The dependency graph controls whether the MDP3 driver can be compiled or loaded.

## Dependencies
Requires MediaTek IOMMU or compile-test, video device support, DMA support, remoteproc, MediaTek MMSYS, CMDQ, and SCP.

## Integration Points
Enables the local `mtk-mdp3` aggregate object from the Makefile. The help text identifies MT8183 support and scaling/color-space conversion behavior.

## Risks
Dependency changes can hide the driver from build configurations. The hard dependencies on CMDQ and SCP reflect runtime architecture: this driver needs firmware-generated configs and command-queue execution.

## Test/Build Signals
`CONFIG_VIDEO_MEDIATEK_MDP3=m/y` should build `mtk-mdp3`. Compile-test builds validate header and dependency portability.
