# Research: sources/linux/drivers/media/platform/nvidia/tegra-vde/Makefile

## Purpose
This Makefile defines the object composition for the Tegra VDE decoder driver.

## Important APIs/data structures
`tegra-vde-y` combines `vde.o`, `iommu.o`, `dmabuf-cache.o`, `h264.o`, and `v4l2.o`. `obj-$(CONFIG_VIDEO_TEGRA_VDE)` emits the combined `tegra-vde.o` module or built-in object.

## Control flow
Kbuild compiles each component and links them into one logical driver when `VIDEO_TEGRA_VDE` is enabled.

## Dependencies
The rule relies on Kconfig to select the media, H.264, DMA, IOMMU, and SRAM helpers required by the individual object files.

## Integration points
This build composition ties low-level device setup, IOMMU mapping, DMA-buf caching, H.264 hardware programming, and V4L2 mem2mem glue into one driver.

## Risks
The listed object files are tightly coupled through `vde.h`; missing any one component breaks link-time symbol resolution. Changes to shared state in `vde.h` can affect all objects in this combined module.

## Test/build signals
Expected signals are clean compilation of all listed objects and successful final link of `tegra-vde.o`.
