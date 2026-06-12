# Research: sources/linux/drivers/media/platform/nvidia/tegra-vde/Kconfig

## Purpose
This Kconfig file exposes the NVIDIA Tegra Video Decoder Engine driver as a V4L2 memory-to-memory decoder option.

## Important APIs/data structures
The symbol is `VIDEO_TEGRA_VDE`, a tristate option. It depends on V4L2 mem2mem driver support, Tegra architecture or compile test, and video-device support. It selects shared DMA buffers, IOVA/IOMMU support, media controller, SRAM, vb2 DMA-contig and DMA-SG backends, V4L2 H.264 helpers, and V4L2 mem2mem core.

## Control flow
Selecting the option enables the subdirectory Makefile to build the combined Tegra VDE module from core, IOMMU, dmabuf-cache, H.264, and V4L2 files.

## Dependencies
The symbol depends on media mem2mem infrastructure and Tegra-compatible hardware. Selected helpers reflect the driver's need for stateless H.264 controls, media requests, mixed DMA buffer types, SRAM IRAM allocation, and optional IOMMU mapping.

## Integration points
This option is sourced from the parent NVIDIA media Kconfig and controls the `tegra-vde.o` module.

## Risks
The driver is stateless H.264-focused; enabling it does not imply support for all Tegra video formats. Runtime still needs device-tree resources, reset controls, clocks, SRAM, and compatible SoC data.

## Test/build signals
Build signal is successful `CONFIG_VIDEO_TEGRA_VDE=m` or built-in compilation. Runtime signals include platform probe, V4L2 mem2mem registration, media-device registration, and H.264 request decode operation.
