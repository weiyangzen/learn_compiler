# Research: sources/linux/arch/powerpc/sysdev/dart_iommu.c

## Purpose
Implements DMA/IOMMU support for Apple U3/U4 and IBM CPC925 DART hardware, including table allocation, mapping/unmapping, TLB invalidation, and early PCI DMA hookup.

## Important APIs/Data Structures
Global state includes `dart_tablebase`, `dart_tablesize`, `dart`, `dart_emptyval`, `iommu_table_dart`, `dart_dirty`, and `dart_is_u4`. Core routines are `dart_build()`, `dart_free()`, `dart_flush()`, `dart_tlb_invalidate_all()`, `dart_tlb_invalidate_one()`, `dart_init()`, and `iommu_init_early_dart()`. `iommu_table_dart` is configured with `iommu_dart_ops`.

## Control Flow
`iommu_init_early_dart()` finds a compatible DART node, decides U3 vs U4, calls `dart_init()`, and installs PCI controller DMA hooks plus generic `dma_iommu_ops`. `dart_init()` refuses setup when IOMMU is disabled or unnecessary, maps registers, allocates a 16MB-aligned table and dummy page below 2GB, fills the table with a safe “empty” mapping, programs the DART base/size registers, and flushes stale TLBs. Runtime DMA mappings call `dart_build()` to fill table entries and invalidate immediately on U4 or lazily mark dirty on U3; unmaps call `dart_free()` and overwrite entries with the dummy mapping. PM restore reflushes the table and reinstalls `ppc_md.iommu_restore`.

## Dependencies
Depends on OF address lookup, memblock early allocation, PCI bridge controller hooks, generic PowerPC IOMMU infrastructure, cache flush helpers, and suspend hooks. U4 bypass logic also uses OF ancestry to detect direct PCIe attachment.

## Integration Points
Hooks into the architecture PCI DMA path through `pci_controller_ops`, `set_pci_dma_ops()`, and per-device IOMMU table assignment. Also integrates with the PowerPC PM restore callback when enabled.

## Risks
This is boot-time DMA translation code with panic-on-failure behavior for allocation and invalidation timeouts. The dummy-page workaround and cache-sync sequence are hardware-specific and easy to regress. Bypass support is intentionally restricted to certain U4 PCIe devices; widening it incorrectly could expose untranslated DMA.

## Test/Build Signals
Build depends on `CONFIG_U3_DART`. Runtime success is logged as DART initialization for U3/U4, working DMA mappings, and stable resume behavior. Failure signals include panic messages about allocation or TLB flush timeouts, or early `-ENODEV` when the IOMMU is not selected.
