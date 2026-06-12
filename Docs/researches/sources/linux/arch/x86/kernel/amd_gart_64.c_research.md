# Research: sources/linux/arch/x86/kernel/amd_gart_64.c

## Purpose
This file implements the AMD GART-based IOMMU backend for x86-64 PCI DMA, allowing 32-bit-limited devices to DMA on systems with memory above 4 GiB by remapping through the northbridge aperture.

## Important APIs/Data Structures
- Initialization and policy: `gart_iommu_init()`, `gart_iommu_shutdown()`, `gart_parse_options()`, `set_up_gart_resume()`.
- DMA operations: `gart_map_phys()`, `gart_unmap_phys()`, `gart_map_sg()`, `gart_unmap_sg()`, `gart_alloc_coherent()`, `gart_free_coherent()`.
- Internal state includes `iommu_bus_base`, `iommu_size`, `iommu_pages`, `iommu_gatt_base`, `iommu_gart_bitmap`, `next_bit`, `need_flush`, and `gart_unmapped_entry`.
- `gart_dma_ops` is the exported DMA-ops table installed at runtime.

## Control Flow
- Mapping paths first decide whether the aperture is needed (`need_iommu()`), allocate slots from the aperture bitmap, write GART PTEs into `iommu_gatt_base`, and flush the northbridge TLB when required.
- Scatter-gather mapping tries to merge adjacent segments into continuous IOMMU ranges and falls back to simpler per-segment mapping on failure.
- `gart_iommu_init()` decides whether AGP-backed state is available or whether it must build a private GATT. If the platform qualifies, it maps the aperture, reserves part of it for IOMMU space, marks that virtual alias non-present, executes `wbinvd()`, enables GART translations, allocates a scratch page for unmapped entries, and installs `dma_ops`.
- Resume support stores aperture settings with `set_up_gart_resume()` and reprograms northbridges from a syscore resume callback.

## Dependencies
- AMD northbridge helpers from `asm/amd/nb.h`, AGP support, x86 IOMMU helpers, DMA-direct infrastructure, page attribute management, syscore resume hooks, and PCI config access.

## Integration Points
- `aperture_64.c` sets up aperture geometry and can redirect `x86_init.iommu.iommu_init` to `gart_iommu_init()`.
- The generic DMA layer consumes `gart_dma_ops` once this file installs it.
- Northbridge flushing is delegated to `amd_flush_garts()` from `amd_nb.c`.

## Risks
- Out-of-space handling is intentionally pessimistic; forced mappings can degrade into garbage DMA or panic paths if the aperture is exhausted.
- The hardware only remaps to physical addresses below 1 TiB.
- Cache aliasing around the aperture is subtle; the file explicitly unmaps the CPU alias and flushes caches before enabling translations.
- Firmware- or AGP-provided aperture geometry must match across nodes; mismatches disable the backend or force fallback behavior.

## Test/Build Signals
- `pr_info()/pr_warn()/dev_err()` messages document aperture sizing, fallback to software IOMMU, and exhaustion paths.
- A syscore resume callback and installed DMA ops are strong runtime signals that initialization succeeded.
- Build behavior changes with `CONFIG_AGP`, `CONFIG_AGP_AMD64`, and debug/leak options.
