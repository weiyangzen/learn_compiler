# Research: sources/linux/drivers/media/platform/mediatek/mdp/Kconfig

## Purpose
Adds the legacy MediaTek MDP V4L2 mem2mem driver configuration option.

## Important APIs/Data Structures
Defines `VIDEO_MEDIATEK_MDP` as a tristate option for the MT8173 MDP driver. It selects `VIDEOBUF2_DMA_CONTIG`, `V4L2_MEM2MEM_DEV`, and `VIDEO_MEDIATEK_VPU`.

## Control Flow
Kconfig dependency resolution controls whether `mtk-mdp.o` can be built. There is no runtime flow in this file.

## Dependencies
Requires V4L mem2mem drivers, IOMMU or compile test, video device support, MediaTek architecture or compile test, and MTK SMI availability or compile-test exception.

## Integration Points
Connected to the MDP Makefile through `obj-$(CONFIG_VIDEO_MEDIATEK_MDP)`.

## Risks
Dependency drift can make the driver buildable without required VPU/SMI/DMA support or prevent valid compile-test coverage.

## Test/Build Signals
`CONFIG_VIDEO_MEDIATEK_MDP=m` should produce the `mtk-mdp` module with all listed objects and VPU include paths available.
