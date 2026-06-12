# Research: sources/linux/arch/parisc/kernel/pci-dma.c

## Purpose
`pci-dma.c` provides PA-RISC dynamic DMA allocation and cache-synchronization support for PCXL/PCXL2-class systems that lack hardware I/O TLB translation. It builds an uncached kernel virtual mapping window backed by normal physical pages so devices can DMA coherently enough for this platform model.

## Important APIs/Data Structures
The major public APIs are `arch_dma_alloc`, `arch_dma_free`, `arch_sync_dma_for_device`, and `arch_sync_dma_for_cpu`. Core state lives in the PCXL resource allocator variables: `pcxl_dma_start`, `pcxl_res_map`, `pcxl_res_hint`, `pcxl_res_size`, `pcxl_used_bytes`, and `pcxl_used_pages`, protected by `pcxl_res_lock`. Supporting internals include `map_uncached_pages`/`unmap_uncached_pages` for page-table construction and `pcxl_alloc_range`/`pcxl_free_range` for bitmap-based virtual-slot allocation.

## Control Flow
Initialization happens in `pcxl_dma_init`, which sizes the virtual mapping bitmap from `PCXL_DMA_MAP_SIZE`, allocates the bitmap storage, and optionally exposes `/proc/bus/gsc/pcxl_dma`. At allocation time, `arch_dma_alloc` first checks the CPU type, rounds the request to a power-of-two page order, reserves a slot from the PCXL virtual aperture, allocates zeroed physical pages, flushes their kernel dcache state, and installs uncached PTEs mapping the physical pages into that slot. `arch_dma_free` reverses the sequence by tearing down uncached mappings, releasing bitmap state, and freeing the pages. For streaming DMA, `arch_sync_dma_for_device` writes back dirty kernel cache lines, while `arch_sync_dma_for_cpu` either flushes or purges based on transfer direction.

## Dependencies
The file depends on Linux DMA-direct/map-ops interfaces, PA-RISC page-table helpers, TLB purge macros, cacheflush routines, and CPU identification via `boot_cpu_data`. It also uses procfs and seq_file for observability. The implementation assumes PCXL-family behavior and does not attempt to support unrelated PA-RISC CPUs through this backend.

## Integration Points
This code plugs into the architecture DMA API that higher-level drivers call through generic DMA helpers. It also integrates with the PA-RISC MM subsystem by synthesizing uncached kernel mappings and explicitly invalidating TLB entries with `pdtlb` and purge macros. The procfs entry is a lightweight operational hook for inspecting mapping-window pressure on affected systems.

## Risks
The allocator is constrained and brittle by design. `pcxl_alloc_range` panics when the reserved aperture is exhausted or a request spans too many pages, so heavy or fragmented DMA consumers can become fatal rather than gracefully failing. The code manually manipulates kernel page tables and TLB state, which is error-prone under architectural changes. Coherency relies on callers using the sync APIs correctly; misuse will show up as stale or lost DMA data rather than immediate faults.

## Test/Build Signals
Build signals include successful compilation with PA-RISC MM and DMA headers and proper `__initcall` registration. Runtime signals are platform-specific: coherent DMA-capable drivers on PCXL/PCXL2 systems must allocate, transfer, and free buffers without corruption; `/proc/bus/gsc/pcxl_dma` should show sensible accounting; and non-PCXL CPUs should naturally bypass this allocator because `arch_dma_alloc` returns `NULL`.
