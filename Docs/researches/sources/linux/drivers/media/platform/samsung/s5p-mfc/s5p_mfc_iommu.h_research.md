# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_iommu.h

## Purpose
`s5p_mfc_iommu.h` abstracts a small Exynos IOMMU availability check for the MFC driver. It lets the rest of the driver test whether the device has an IOMMU-backed DMA mapping setup without open-coding `CONFIG_EXYNOS_IOMMU` checks.

## Important APIs/Data Structures
- `exynos_is_iommu_available(struct device *dev)` returns true when `CONFIG_EXYNOS_IOMMU` is enabled and `dev_iommu_priv_get(dev)` is non-NULL.
- When Exynos IOMMU support is not configured, the same inline function always returns false.

## Control Flow
The header uses preprocessor selection. In IOMMU-enabled builds it includes `<linux/iommu.h>` and queries device IOMMU private data; otherwise the function compiles to a constant false result.

## Dependencies
The enabled branch depends on the Linux IOMMU API and `struct device`. The disabled branch has no runtime dependency beyond the visible device type.

## Integration Points
The broader MFC driver can include this header while deciding memory layout, DMA allocation, or platform setup behavior for Exynos systems. It is a portability bridge between IOMMU and non-IOMMU configurations.

## Risks
The helper reports only whether IOMMU private data exists; it does not prove that all DMA mappings needed by MFC are configured correctly. In non-`CONFIG_EXYNOS_IOMMU` builds, callers must be prepared for a hard false even on hardware that may conceptually support an IOMMU.

## Test/Build Signals
Compile coverage should include both `CONFIG_EXYNOS_IOMMU=y` and disabled builds. Runtime signals are platform-dependent: on Exynos IOMMU systems the helper should reflect device IOMMU initialization before MFC memory setup proceeds.
