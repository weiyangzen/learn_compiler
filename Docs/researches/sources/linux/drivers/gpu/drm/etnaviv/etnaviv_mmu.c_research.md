# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_mmu.c

## Purpose
`etnaviv_mmu.c` provides version-independent MMU policy for Etnaviv: GEM and command-buffer virtual address allocation, mapping/unmapping scatter-gather memory, eviction/reaping of idle mappings, context lifetime management, and global MMU resource setup.

## Important APIs/Data Structures
Public APIs include `etnaviv_iommu_global_init()`, `etnaviv_iommu_global_fini()`, `etnaviv_iommu_context_init()`, `etnaviv_iommu_context_put()`, `etnaviv_iommu_map_gem()`, `etnaviv_iommu_unmap_gem()`, `etnaviv_iommu_reap_mapping()`, `etnaviv_iommu_get_suballoc_va()`, `etnaviv_iommu_put_suballoc_va()`, `etnaviv_iommu_restore()`, and dump helpers. `struct etnaviv_iommu_context` uses `drm_mm` plus a mapping list.

## Control Flow
Generic map helpers walk SG DMA entries in 4 KiB chunks and call version ops. Address allocation first tries `drm_mm_insert_node_in_range()`, then scans idle mappings for eviction if the address space is full. Exact softpin insertion can reap idle mappings that block the requested range. GEM mapping records context refs and mapping list entries; unmap removes nodes and drops refs. Global init selects MMUv1/MMUv2 from GPU identity, allocates a bad page, optionally allocates the MMUv2 PTA, and shares one global object across GPUs if versions match.

## Dependencies
This file depends on `drm_mm`, SG DMA mappings, GEM object state, command-buffer suballocator mapping, MMUv1/MMUv2 ops, and GPU identity feature bits.

## Integration Points
Submit pinning calls `etnaviv_gem_mapping_get()`, which reaches these mapping paths. GPU startup uses `etnaviv_iommu_context_init()` for command buffers and `etnaviv_iommu_restore()` before FE execution.

## Risks
Mapping lifetime spans GEM object locks, context locks, GPU activity refs, and scheduler retirement. Idle reaping must not remove mappings still in use. MMUv1 command buffers must remain in a valid linear window. Global MMU version mismatches across GPUs are rejected.

## Test/Build Signals
Build with both MMU versions. Runtime signals include successful GEM pin/unpin, softpin exact-address behavior, IOVA reuse after idle reaping, command-buffer mapping, MMU dump generation, and clean global resource teardown.
