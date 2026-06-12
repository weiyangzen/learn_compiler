# Research: sources/linux/include/linux/swiotlb.h

## Purpose
This header defines the Software I/O TLB interface used for DMA bounce buffering when devices cannot directly address target memory or when restricted DMA pools are required.

## Important APIs/Data Structures
Constants include SWIOTLB flags, IO TLB segment size, slab shift/size, and default pool size. Core structures are `struct io_tlb_pool` and `struct io_tlb_mem`. APIs include initialization and teardown, pool lookup, active/allocated checks, max mapping size, mapping and unmapping functions, CPU/device sync functions, debug printing, and restricted-pool allocation/free helpers.

## Control Flow
Initialization creates default or late pools. Device setup attaches DMA IO TLB memory. Mapping calls allocate bounce slots and return a DMA address; unmap and sync wrappers first call `swiotlb_find_pool()` to determine whether the address belongs to a SWIOTLB pool, then invoke internal helpers only for bounced buffers. Dynamic pools use a memory barrier before checking `dma_uses_io_tlb` and the pool list.

## Dependencies
The header depends on device, DMA direction, init, basic types, limits, spinlocks, and workqueues. Dynamic support also uses list and RCU members inside the data structures.

## Integration Points
It integrates with the DMA mapping layer, device DMA state, memory encryption/remapping paths, debugfs accounting, dynamic SWIOTLB growth, and restricted DMA pool allocation.

## Risks
Incorrect pool detection can skip necessary cache synchronization or unmapping. Dynamic pool ordering depends on the documented barrier pairing. Forced bounce state changes DMA behavior globally for a device. Disabled configuration stubs return permissive defaults such as `SIZE_MAX` mapping size and inactive state.

## Test/Build Signals
Build signals include `CONFIG_SWIOTLB`, `CONFIG_SWIOTLB_DYNAMIC`, `CONFIG_DEBUG_FS`, and `CONFIG_DMA_RESTRICTED_POOL` combinations. Runtime signals include successful DMA on addressing-limited devices, correct sync for bounced mappings, no leaks in pool accounting, and debugfs high-water data matching stress tests.
