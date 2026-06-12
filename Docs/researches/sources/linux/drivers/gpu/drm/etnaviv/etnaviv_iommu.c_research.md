# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_iommu.c

## Purpose
`etnaviv_iommu.c` implements MMUv1 page-table operations and context allocation for older Vivante cores. MMUv1 uses a single shared GPU address space backed by a flat page table and a linear memory window beginning at `0x80000000`.

## Important APIs/Data Structures
`struct etnaviv_iommuv1_context` embeds `struct etnaviv_iommu_context` and adds `pgtable_cpu`/`pgtable_dma`. `etnaviv_iommuv1_ops` supplies `free`, `map`, `unmap`, `dump_size`, `dump`, and `restore` callbacks. Public allocator: `etnaviv_iommuv1_context_alloc()`.

## Control Flow
Allocation serializes on `global->lock` and returns the existing shared context if present. Otherwise it allocates a 2 MiB write-combined page table, fills all entries with the global bad-page DMA address, initializes `drm_mm` over the MMUv1 GPU range, and records the shared context. Mapping and unmapping accept only 4 KiB pages and update the flat page table entry. Restore installs memory-base registers for multiple GPU clients and writes the same page-table DMA address into FE/TX/PE/PEZ/RA MMU registers.

## Dependencies
The file depends on DMA allocation, `drm_mm`, `state_hi.xml.h` register definitions, `gpu_write()`, and shared `etnaviv_mmu.h` types.

## Integration Points
Generic mapping policy in `etnaviv_mmu.c` invokes these ops through `context->global->ops`. GPU startup and context restore call into `etnaviv_iommuv1_restore()`.

## Risks
MMUv1 lacks cheap context switching, so all users share one context. Map/unmap return errors for non-4K sizes. Address calculations assume the `GPU_MEM_START` window. Incorrect memory base programming can break FE command fetch and texture/render accesses.

## Test/Build Signals
Build with Etnaviv on an MMUv1-capable configuration. Runtime signals include one shared context, valid command-buffer window placement below MMUv1 limits, page-table dumps of 2 MiB, and successful GPU restore after reset.
