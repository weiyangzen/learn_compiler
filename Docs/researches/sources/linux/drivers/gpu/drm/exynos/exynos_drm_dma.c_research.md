# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_dma.c

## Purpose
This file centralizes DMA/IOMMU registration for Exynos DRM subdevices. It chooses a shared DMA mapping device, creates or locates an IOMMU mapping when enabled, and attaches/detaches display and accelerator devices to the DRM DMA address space.

## Important APIs/data structures
- `exynos_drm_register_dma()` sets `priv->dma_dev`, creates/gets `priv->mapping`, and attaches a subdevice.
- `exynos_drm_unregister_dma()` detaches a subdevice when IOMMU support is enabled.
- `exynos_drm_cleanup_dma()` releases the shared mapping and clears DMA state at master unbind.
- Internal `drm_iommu_attach_device()` and `drm_iommu_detach_device()` abstract ARM DMA-IOMMU and generic IOMMU-DMA configurations.

## Control flow
Subdrivers call `exynos_drm_register_dma()` from component bind. The first caller becomes the DMA device used by GEM allocation helpers through `to_dma_dev()`. When `CONFIG_EXYNOS_IOMMU` is disabled, registration only records the DMA device. With IOMMU enabled, the code creates an ARM mapping or uses the existing IOMMU-DMA domain, then attaches each subdevice. On detach, it restores the previous ARM IOMMU mapping if one was saved in `dma_priv`.

## Dependencies
The file depends on Linux DMA mapping operations, IOMMU APIs, platform devices, and `drm/exynos_drm.h`. It conditionally depends on `<asm/dma-iommu.h>` for `CONFIG_ARM_DMA_USE_IOMMU`.

## Integration points
G2D, FIMC, GSC, and display controller bind paths call registration so GEM buffers and hardware engines share consistent DMA addresses. `exynos_drm_gem.c` allocates buffers against `to_dma_dev(dev)`, so the chosen `priv->dma_dev` affects all buffer allocation and mmap behavior.

## Risks
All attached devices must have compatible DMA ops; otherwise registration fails with `-EINVAL`. The first registered device becomes global DMA anchor, so component bind order can influence allocation behavior. Missing IOMMU mapping returns `-ENODEV`, which can prevent the whole DRM master from binding. Incorrect detach/restore handling can break later deferred probes or modular reloads.

## Test/build signals
Build signals depend on `CONFIG_EXYNOS_IOMMU`, `CONFIG_ARM_DMA_USE_IOMMU`, and `CONFIG_IOMMU_DMA` combinations. Runtime signals include successful component bind, the log line naming the DMA mapping device, and working GEM scanout or accelerator DMA with and without IOMMU enabled.
