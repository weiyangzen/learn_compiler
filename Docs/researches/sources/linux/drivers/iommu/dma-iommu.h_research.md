# Research: sources/linux/drivers/iommu/dma-iommu.h

## Purpose

This header declares the generic DMA-IOMMU helper interface used by IOMMU drivers and DMA/MSI setup code. It also provides compile-time stubs when `CONFIG_IOMMU_DMA` is disabled so callers can build without the DMA-IOMMU implementation.

## Important APIs/Data Structures

- `iommu_setup_dma_ops()` enables DMA-IOMMU use for a device/domain pair.
- `iommu_get_dma_cookie()`, `iommu_put_dma_cookie()`, and `iommu_put_msi_cookie()` manage domain cookie lifetime.
- `iommu_dma_init_fq()` initializes deferred IOVA flush queues for a DMA domain.
- `iommu_dma_get_resv_regions()` contributes generic DMA/MSI reserved regions to driver-specific reserved-region callbacks.
- `iommu_dma_sw_msi()` maps software-managed MSI doorbells through an IOMMU domain.
- `iommu_dma_forcedac` exposes the `iommu.forcedac` policy flag to other code.

## Control Flow

When `CONFIG_IOMMU_DMA=y`, this header exposes real function declarations implemented in `dma-iommu.c`. When disabled, callers get no-op or error-returning inline stubs: DMA setup does nothing, cookie acquisition returns `-ENODEV`, flush queue initialization and MSI mapping fail, and reserved-region contribution is empty.

## Dependencies

The header depends only on `<linux/iommu.h>` for the core types and assumes other referenced types such as `struct device`, `struct list_head`, and `struct msi_desc` are available through kernel header context. Its behavior is controlled by `CONFIG_IOMMU_DMA`.

## Integration Points

- ARM SMMU and Exynos drivers include this header to call `iommu_dma_get_resv_regions()`.
- IOMMU core/domain setup code can call cookie and DMA setup helpers through these declarations.
- MSI setup code can call `iommu_dma_sw_msi()` when a domain has a DMA or MSI cookie.

## Risks

The disabled-config stubs make functionality silently unavailable except for negative return values; callers must handle `-ENODEV` or no-op behavior correctly. The header does not define the richer DMA mapping helpers from `dma-iommu.c`, so only the intended internal interface is visible here. Any new caller expecting reserved regions or MSI remapping must be valid in both enabled and disabled configurations.

## Test/Build Signals

Compile testing should include both `CONFIG_IOMMU_DMA=y` and `n`. With the option enabled, link errors would catch missing implementations in `dma-iommu.c`; with it disabled, consumers should still compile and either skip DMA-IOMMU behavior or handle error returns. Runtime signals are indirect through drivers that use the helpers for reserved regions and MSI remap.
