# Research: sources/linux/arch/x86/kernel/pci-dma.c

## Purpose
This file owns early x86 PCI DMA backend selection. It decides whether the kernel should use hardware IOMMUs, SWIOTLB bounce buffering, or Xen-specific DMA ops, and it parses the `iommu=` command line.

## Important APIs/Data Structures
Important globals are the exported `dma_ops` pointer and boot-time policy flags such as `no_iommu`, `force_iommu`, `iommu_merge`, `iommu_detected`, and `x86_swiotlb_enable`. Entry points are `pci_iommu_alloc()`, `iommu_setup()` via `early_param("iommu", ...)`, and `pci_iommu_init()` via `rootfs_initcall`.

## Control Flow
`iommu_setup()` parses comma-separated options and mutates the global policy. `pci_iommu_alloc()` runs very early, selecting Xen SWIOTLB directly for PV guests or otherwise detecting SWIOTLB needs, GART holes, AMD IOMMU, and Intel DMAR before calling `swiotlb_init()`. Later, `pci_iommu_init()` invokes `x86_init.iommu.iommu_init()` and either prints SWIOTLB status or tears the software bounce buffer back down if hardware IOMMU setup disabled it.

## Dependencies
It depends on SWIOTLB, Xen SWIOTLB, AMD and Intel IOMMU discovery, memblock sizing, DMA map ops, and `x86_init.iommu`.

## Integration Points
The result controls the architecture-wide DMA implementation through `dma_ops`. PCI quirk code also hooks here: the VIA DAC fixup forces 32-bit DMA limits on affected bridges.

## Risks
Order matters: encrypted-memory guests may require forced bounce buffering even when hardware IOMMUs exist, and Xen guests bypass the normal path. Misparsed `iommu=` options or mismatched init ordering can leave the platform with unusable DMA routing.

## Test/Build Signals
Boot logs report whether SWIOTLB is active. Build behavior changes with `CONFIG_SWIOTLB`, `CONFIG_SWIOTLB_XEN`, and IOMMU-related configs; runtime confirmation comes from successful DMA on large-memory and encrypted-memory systems.
