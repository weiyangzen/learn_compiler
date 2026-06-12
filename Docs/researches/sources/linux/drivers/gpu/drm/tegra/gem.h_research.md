# Research: sources/linux/drivers/gpu/drm/tegra/gem.h

## Purpose
`gem.h` defines the Tegra GEM object model used by KMS framebuffers, host1x command submission, PRIME sharing, and CPU mmap paths.

## Important APIs/data structures
The central data structure is `struct tegra_bo`, containing a DRM GEM object, host1x BO wrapper, flags, SG table, IOVA, CPU virtual address, optional imported `dma_buf`, optional DRM MM node, page array, mapping size, and `struct tegra_bo_tiling`. It defines tiling modes (`PITCH`, `TILED`, `BLOCK`), sector layouts (`TEGRA`, `GPU`), and the `TEGRA_BO_BOTTOM_UP` flag. Inline helpers convert from DRM GEM or host1x BO to `struct tegra_bo`.

## Control flow
The header captures the memory-state matrix for allocated/imported buffers under DMA API or explicit IOMMU API management. Callers create BOs, optionally create GEM handles, mmap them, export/import dma-bufs, and look them up as host1x BOs for submission or scanout.

## Dependencies
It depends on Linux host1x, DRM core, and DRM GEM declarations. Function prototypes are implemented by `gem.c` and consumed by framebuffer, fbdev, plane, and submit-related code.

## Integration points
`fb.c` stores `tegra_bo` instances as framebuffer planes. `plane.c` pins them and reads tiling data. Engine submit paths use `tegra_gem_lookup()` to convert handles into host1x BOs. PRIME APIs integrate with dma-buf users outside the Tegra DRM driver.

## Risks
The same structure represents several allocation/import modes, so only certain fields are valid in each mode. Misinterpreting `iova`, `vaddr`, `pages`, `sgt`, or `dma_buf` can lead to bad DMA mappings or invalid CPU mappings. Tiling metadata is mutable state on the BO, while framebuffer modifiers are separately interpreted by `fb.c`.

## Test/build signals
Compilation verifies shared type visibility across Tegra DRM. Runtime validation comes through GEM allocation, framebuffer creation, PRIME import/export, host1x pinning, and mmap tests under both IOMMU and non-IOMMU configurations.
