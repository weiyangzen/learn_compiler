# Research: sources/linux/net/xdp/xsk_buff_pool.c

## Purpose

`xsk_buff_pool.c` manages AF_XDP buffer pools backed by UMEM. It creates pool metadata, assigns pools to netdevices, manages shared pools, DMA maps, XDP buffer allocation/free, fill/completion queues, TX descriptor storage, and raw address/DMA helpers.

## Important APIs/Data Structures

- `xp_create_and_assign_umem()` creates a pool over an `xdp_umem`.
- `xp_assign_dev()` and `xp_assign_dev_shared()` bind pools to devices and negotiate copy/zero-copy behavior.
- `xp_clear_dev()`, `xp_get_pool()`, `xp_put_pool()`, and `xp_destroy()` manage pool lifetime.
- `xp_dma_map()`/`xp_dma_unmap()` manage driver DMA mappings.
- `xp_alloc()`, `xp_alloc_batch()`, `xp_can_alloc()`, and `xp_free()` manage XDP buffers.
- Raw helpers expose data, DMA, and metadata context for descriptors.

## Control Flow

Pool creation allocates heads, optional TX descriptor storage, initializes chunk geometry, queue pointers, free lists, locks, and one head per UMEM chunk. Device assignment registers the pool at the queue ID, sets need-wakeup state, falls back to copy mode unless zero-copy is forced, validates driver XDP socket support and frame size, calls `ndo_bpf(XDP_SETUP_XSK_POOL)`, and requires drivers to DMA map buffers for zero-copy. Allocation consumes valid addresses from the fill ring or recycled free list and returns initialized `xdp_buff` objects. Release is deferred through workqueue, clears device registration, destroys queues, releases UMEM, and frees pool memory.

## Dependencies

The file depends on netdevice queue registration helpers from `xsk.c`, driver `ndo_bpf` XSK pool setup, DMA mapping APIs, UMEM page and address arrays, XSK ring helpers, XDP buffer structures, and RCU-protected socket TX lists.

## Integration Points

`xsk.c` creates pools during bind and releases them from socket destruction. Network drivers use exported allocation, DMA, wakeup, and raw address helpers to implement AF_XDP zero-copy RX/TX. Shared UMEM sockets can either share a pool on the same queue or create another pool for another queue/device.

## Risks

Zero-copy setup must cleanly fall back to copy mode unless forced. DMA mappings are shared per UMEM and netdevice, so refcounts must match pool users. Descriptor address validation differs for aligned and unaligned mode and must prevent crossing non-contiguous pages. Deferred release is needed because device and queue teardown require RTNL and driver synchronization.

## Test/Build Signals

Tests should cover copy fallback, forced zero-copy failure, successful driver zero-copy setup, shared UMEM same-queue and cross-queue cases, DMA map reuse/unmap, fill-ring invalid descriptors, batched allocation, free-list reuse, SG frame-size validation, and need-wakeup state.
