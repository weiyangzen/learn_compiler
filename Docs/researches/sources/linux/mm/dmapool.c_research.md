# Research: sources/linux/mm/dmapool.c

## Purpose

`dmapool.c` implements the generic coherent DMA pool allocator for small, fixed-size DMA-able objects. It obtains larger coherent DMA allocations from `dma_alloc_coherent()`, subdivides them into aligned blocks that respect an optional boundary, and hands blocks to drivers through the public `dma_pool_*` and device-managed `dmam_pool_*` APIs.

## Important APIs/Data Structures

- `struct dma_pool` records pool-wide state: page list, spinlock, free-list head, block/page/active counters, device, block size, allocation size, boundary, NUMA node, name, and membership in `dev->dma_pools`.
- `struct dma_page` records each coherent allocation's CPU virtual address and DMA address.
- `struct dma_block` is embedded in each free block and links the free list while preserving the block DMA address.
- `dma_pool_create_node()` validates size/alignment/boundary, allocates pool metadata, links the pool into the device's pool list, and creates the `pools` sysfs attribute on first use.
- `dma_pool_alloc()` pops a block or allocates/initializes a new coherent page, returns the CPU address, and stores the DMA handle.
- `dma_pool_free()` validates/debug-poisons the block, pushes it back on the free list, and decrements active count.
- `dma_pool_destroy()` removes sysfs/list state and releases coherent pages if the pool is not still busy.
- `dmam_pool_create()` and `dmam_pool_destroy()` wrap pool lifetime in devres.

## Control Flow

Pool creation normalizes alignment and size, computes the coherent allocation size, clamps the boundary to the allocation, initializes locks/lists, and registers the pool under the device while serialized by `pools_reg_lock` and `pools_lock`. Allocation first tries `pool_block_pop()` under `pool->lock`; if no block is available, it drops the spinlock, allocates a `struct dma_page` plus coherent memory, reacquires the spinlock, subdivides the page with `pool_initialise_page()`, and pops one block.

Freeing acquires the same spinlock, performs optional debug validation against double-free or bad DMA handle, poisons or zeroes memory depending on debug/init settings, and links the block onto the free list. Destruction unregisters the pool from the device and either frees all page allocations or, if active blocks remain, reports the pool as busy and intentionally avoids freeing coherent memory that may still be in use.

## Dependencies

The implementation depends on the DMA mapping API, device core sysfs/devres support, kernel list/mutex/spinlock primitives, slab allocation, poison constants, NUMA-aware allocation helpers, and memory-init policy helpers such as `want_init_on_alloc()` and `want_init_on_free()`.

## Integration Points

Drivers use the exported pool API for coherent DMA descriptors or similarly small device-visible objects. The pool is also visible through a device sysfs `pools` file that reports per-pool active block count, total block count, block size, and page count. Device-managed pools integrate with driver detach through devres release callbacks.

## Risks

Correct DMA address pairing is critical: a wrong handle on free is caught only under debug builds, while non-debug mode trusts callers. The allocator uses one spinlock for the pool free list and counters, so contention can matter for high-frequency descriptor paths. Destroying a busy pool logs an error and skips freeing coherent pages, avoiding use-after-free at the cost of a leak. Boundary handling relies on power-of-two validation and on `pool_initialise_page()` skipping blocks that would cross the configured boundary.

## Test/Build Signals

Exported symbols make this file part of driver-visible kernel ABI. Build behavior changes when `CONFIG_SLUB_DEBUG_ON` enables `DMAPOOL_DEBUG`. Runtime signals include device sysfs `pools` output, `dev_err()` messages for corrupted blocks, double-free, bad DMA address, and busy destroy, plus allocation failures returning `NULL`.
