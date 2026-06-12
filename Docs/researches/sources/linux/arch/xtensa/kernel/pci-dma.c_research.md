# Research: sources/linux/arch/xtensa/kernel/pci-dma.c

## Purpose
- Implements Xtensa DMA cache-maintenance hooks and coherent-memory uncached remapping for PCI-capable MMU systems.

## Important APIs/Data Structures
- `arch_sync_dma_for_cpu()`, `arch_sync_dma_for_device()`, `arch_dma_prep_coherent()`, and `arch_dma_set_uncached()`.
- Internal helper `do_cache_op()` that handles highmem and non-highmem pages uniformly.

## Control Flow
- The sync hooks choose invalidate or flush behavior based on DMA direction and only flush to the device side when write-back D-cache semantics require it.
- `do_cache_op()` maps highmem pages a page at a time with `kmap_atomic()` so the same cache helper can cover arbitrary physical ranges.
- On MMU systems `arch_dma_set_uncached()` remaps a cached virtual address into the bypass segment instead of copying memory.

## Dependencies
- Depends on generic DMA-map APIs, page/highmem helpers, cache-flush routines, and Xtensa segment-address constants.

## Integration Points
- Used by the generic DMA layer and any PCI or platform driver that relies on coherent or explicitly synchronized DMA mappings.

## Risks
- Cache-maintenance bugs here show up as silent device data corruption. The highmem iteration logic and direction-specific semantics both need to stay exact.

## Test/Build Signals
- Build signal is successful compilation under `CONFIG_MMU`.
- Runtime signals are coherent DMA transfers and correct uncached access for buffers exposed to devices.
