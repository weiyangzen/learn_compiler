# Research: sources/linux/arch/arm/mm/dma-mapping.c

## Purpose
- Provides the full ARM DMA allocation, remapping, cache-maintenance, CMA, atomic-pool, and optional IOMMU mapping implementation backing the generic DMA API on MMU-enabled ARM systems.

## Important APIs/Data Structures
- Allocation/free machinery: `__dma_alloc`, `__arm_dma_free`, allocator vtables (`simple_allocator`, `cma_allocator`, `pool_allocator`, `remap_allocator`), and bookkeeping `struct arm_dma_buffer` list.
- Cache/DMA sync entry points such as `arch_sync_dma_for_device`, `arch_sync_dma_for_cpu`, `dma_cache_maint_page`, and IOMMU helpers (`arm_iommu_*`).
- Boot/early init helpers `early_coherent_pool`, `atomic_pool_init`, `dma_contiguous_early_fixup`, and `dma_contiguous_remap`.
- Architecture ops tables and exported interfaces near the end of the file that connect to `dma_map_ops`, sgtable helpers, mmap helpers, and IOMMU DMA flows.

## Control Flow
- The file first establishes backing allocation strategies: direct page allocation, contiguous CMA allocation, remapped uncached mappings, and the preallocated atomic coherent pool.
- `__dma_alloc` chooses an allocator based on DMA mask, blocking context, device CMA availability, coherency requirements, and whether a kernel virtual address is requested; successful allocations are tracked in `arm_dma_bufs` so free can identify the matching strategy later.
- Non-coherent buffers are zeroed and cleaned by `__dma_clear_buffer`, optionally remapped with DMA-safe attributes (`pgprot_dmacoherent` or writecombine), and later restored/freed via the matching allocator-specific free routine.
- For streaming DMA, cache-maintenance helpers transition ownership between CPU and device, while the optional IOMMU path allocates IO virtual address space, maps pages/scatterlists, and exposes specialized mmap/get_sgtable/sync operations.
- Boot-time init allocates the atomic coherent pool after CMA is ready, and `dma_contiguous_remap` retags low-memory CMA windows as `MT_MEMORY_DMA_READY` mappings to avoid attribute conflicts.

## Dependencies
- Pulls in generic DMA API, genalloc, CMA, IOMMU, scatterlist, vmalloc, memblock, and device infrastructure headers.
- Depends heavily on ARM page-table/cache helpers from `asm/cacheflush.h`, `asm/tlbflush.h`, `asm/dma-iommu.h`, `asm/mach/map.h`, `asm/system_info.h`, local `dma.h`, and local `mm.h`.
- Interacts with Xen and architecture machine descriptors for platform-specific constraints.

## Integration Points
- Implements the ARM-side DMA ops consumed by drivers through the generic Linux DMA API.
- Coordinates with `mmu.c`/`ioremap.c` style attribute handling through `pgprot` and ARM mem-type rules.
- Uses `dma_contiguous_reserve`/CMA from early memory init and can hand off to ARM IOMMU mapping helpers when an IOMMU-backed device is configured.

## Risks
- This file is one of the highest-risk MM components because it combines allocator lifetime, cache coherency, page attributes, atomic-context constraints, and optional IOMMU mappings in one subsystem.
- Mismatched allocator bookkeeping in `arm_dma_bufs` can cause invalid frees or attribute restoration on the wrong pages.
- Any bug in non-coherent sync direction handling or lowmem remap attributes leads to hardware-only DMA corruption that is difficult to reproduce in emulation.

## Test/Build Signals
- Build signals come from `CONFIG_CMA`, `CONFIG_DMA_CMA`, `CONFIG_IOMMU_DMA`, debug options such as `CONFIG_DMA_API_DEBUG`, and architecture memory-model settings.
- Boot logs mention coherent-pool success/failure and DMA remap behavior.
- Runtime signals include DMA-API warnings, failed coherent allocations, sg/IOMMU map errors, or stale DMA buffers seen by drivers.
