# Research: sources/linux/kernel/dma/swiotlb.c

## Purpose
`swiotlb.c` implements the software I/O TLB bounce-buffer allocator used when a device cannot directly DMA to the original memory address or when forced bouncing is required. It supports early and late pool initialization, optional dynamic pool growth, buffer slot allocation, data bouncing, debugfs accounting, and restricted DMA pools.

## Important APIs/Data Structures
- `struct io_tlb_slot` records each slot's original physical address, allocation size, free-list count, and padding slot count.
- `struct io_tlb_area` tracks per-area lock, used-slot count, and next search index.
- `io_tlb_default_mem` is the default `struct io_tlb_mem`; with `CONFIG_SWIOTLB_DYNAMIC` it owns an RCU list of pools and a worker for growth.
- Boot/config APIs include `setup_io_tlb_npages()`, `swiotlb_size_or_default()`, `swiotlb_adjust_size()`, `swiotlb_init_remap()`, `swiotlb_init()`, `swiotlb_init_late()`, `swiotlb_update_mem_attributes()`, and `swiotlb_exit()`.
- Mapping APIs include `swiotlb_tbl_map_single()`, `__swiotlb_tbl_unmap_single()`, `__swiotlb_sync_single_for_device()`, `__swiotlb_sync_single_for_cpu()`, and `swiotlb_map()`.
- State/query helpers include `swiotlb_dev_init()`, `__swiotlb_find_pool()`, `is_swiotlb_allocated()`, `is_swiotlb_active()`, `default_swiotlb_base()`, `default_swiotlb_limit()`, and `swiotlb_max_mapping_size()`.
- Restricted-pool APIs under `CONFIG_DMA_RESTRICTED_POOL` include `swiotlb_alloc()`, `swiotlb_free()`, and reserved-memory callbacks.

## Control Flow
The `swiotlb=` early parameter can set slot count, area count, and force/noforce behavior. Initialization allocates a low or unrestricted bounce buffer, slot descriptors, and per-area metadata, then seeds the slot free lists. Late initialization uses the page allocator instead of memblock. Dynamic mode can add default pools in a workqueue or create transient per-device pools when immediate allocation is needed. Mapping computes the required alignment offset, searches per-CPU distributed areas for contiguous slots, records original addresses, copies data into the bounce buffer for device-visible mappings, and returns an unencrypted DMA address. Unmapping syncs data back for `DMA_FROM_DEVICE` or bidirectional mappings, then releases slots or removes a transient pool. Sync APIs copy in the appropriate direction without freeing the mapping.

## Dependencies
- DMA direct, DMA map ops, device masks, segment boundaries, and minimum alignment masks.
- Memblock, page allocator, highmem copy helpers, RCU lists, spinlocks, workqueues, and debugfs.
- Memory encryption APIs such as `set_memory_decrypted()` and `set_memory_encrypted()`.
- KMSAN unpoisoning, tracepoints from `trace/events/swiotlb.h`, and confidential-computing checks.
- Optional device-tree reserved memory support under `CONFIG_DMA_RESTRICTED_POOL`.

## Integration Points
- Called by DMA direct paths when a device needs bounce buffering.
- Device initialization wires `dev->dma_io_tlb_mem` to the default pool and prepares dynamic per-device pool lists.
- Debugfs exposes pool size, used slots, high-water mark, and transient slot counts.
- Restricted DMA pools bind reserved memory regions to devices using `RESERVEDMEM_OF_DECLARE("restricted-dma-pool")`.
- Atomic dynamic allocation can integrate with the coherent DMA pool implementation for encrypted-memory systems.

## Risks
- Slot allocation must preserve alignment, segment-boundary, and area-local free-list invariants; mistakes can corrupt slot accounting or return DMA addresses a device cannot use.
- Bounce copying must handle highmem and partial writes correctly, or data loss can occur when devices write only part of a buffer.
- Memory encryption transitions can intentionally leak pages if re-encryption fails.
- Dynamic pool RCU ordering and `dev->dma_uses_io_tlb` barriers are concurrency-sensitive.
- Pool exhaustion is runtime-visible and can fail DMA mappings even when system memory is otherwise available.

## Test/Build Signals
- Build behavior varies with `CONFIG_SWIOTLB_DYNAMIC`, `CONFIG_DEBUG_FS`, `CONFIG_DMA_RESTRICTED_POOL`, `CONFIG_DMA_COHERENT_POOL`, and memory encryption support.
- Boot logs report SWIOTLB size, area count, remap failures, and fallback sizing.
- Runtime diagnostics include `trace_swiotlb_bounced`, warnings for full pools, invalid restricted pools, overflow checks, and debugfs counters.
- Tests should cover forced bouncing, DMA mask-limited devices, highmem buffers, sync directions, transient dynamic pools, restricted reserved-memory pools, and pool teardown.
