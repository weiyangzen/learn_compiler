# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/alloc.c

## Purpose
This file provides mlx4 resource allocation primitives: bitmap-backed ID allocation, priority zone allocation, coherent DMA buffer allocation, doorbell page allocation, and combined hardware queue resources.

## Important APIs/Data Structures
Important APIs include `mlx4_bitmap_alloc()`, `mlx4_bitmap_alloc_range()`, `mlx4_bitmap_free_range()`, `mlx4_bitmap_init()`, zone allocator functions, `mlx4_buf_alloc()`, `mlx4_buf_free()`, `mlx4_db_alloc()`, `mlx4_db_free()`, `mlx4_alloc_hwq_res()`, and `mlx4_free_hwq_res()`. Key structures are `struct mlx4_bitmap`, `struct mlx4_zone_allocator`, `struct mlx4_zone_entry`, `struct mlx4_buf`, `struct mlx4_db_pgdir`, `struct mlx4_db`, and `struct mlx4_hwq_resources`.

## Control Flow
Bitmap allocation finds free bits, wraps with `top`/`mask`, and updates availability under a spinlock. Zone allocation layers priority/fallback policy on top of bitmaps. Buffer allocation chooses one coherent direct buffer for small sizes or page-sized coherent chunks for larger sizes. Doorbell allocation searches existing page directories, allocates a new coherent page if needed, and frees empty page directories. Hardware queue allocation combines a doorbell record, direct buffer, MTT initialization, and MTT population with unwind labels.

## Dependencies
The file depends on Linux bitmap, DMA mapping, slab/vmalloc helpers, and mlx4 internal definitions from `mlx4.h`. It calls MTT helpers and uses `dev->persist->pdev->dev` as the DMA device.

## Integration Points
`en_cq.c` uses `mlx4_alloc_hwq_res()`/`mlx4_free_hwq_res()` for Ethernet completion queues. `cq.c` relies on bitmap allocation for CQ numbers. Exported buffer and doorbell helpers are available to other mlx4 clients.

## Risks
`struct mlx4_zone_entry` visibly declares `int offset;` twice, which is a compile-time structural issue in this source snapshot. Allocation/free paths depend on callers supplying matching sizes and counts. Zone fallback policies can allocate from a different zone than requested, so returned UID handling is important. Doorbell freeing coalesces order-0 allocations and must remain consistent with bitmap state.

## Test/Build Signals
Build should catch duplicate structure members and prototype mismatches. Runtime tests should exercise allocation exhaustion, wraparound, aligned range allocation, zone fallback, large and small DMA buffers, doorbell coalescing, and unwind paths in `mlx4_alloc_hwq_res()`.
