# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/alloc.c

## Purpose

This file provides mlx5 core allocation helpers for DMA-backed fragmented buffers and doorbell record pages. It allocates coherent DMA pages with optional NUMA node targeting, tracks doorbell slots within shared pages, and fills physical address arrays for firmware command inputs.

## Important APIs and Data Structures

- `struct mlx5_db_pgdir`: one coherent doorbell page, a bitmap of free cache-line-sized slots, CPU pointer `db_page`, DMA address `db_dma`, and list node.
- `mlx5_frag_buf_alloc_node()`: allocates an `mlx5_frag_buf` as page-sized coherent DMA fragments on a requested NUMA node.
- `mlx5_frag_buf_free()`: frees the fragments allocated by `mlx5_frag_buf_alloc_node()`.
- `mlx5_db_alloc_node()`: allocates one doorbell record from an existing or new `mlx5_db_pgdir`.
- `mlx5_db_free()`: returns a doorbell slot and frees the whole page when all slots are free.
- `mlx5_fill_page_frag_array_perm()` and `mlx5_fill_page_frag_array()`: write firmware physical address arrays from fragment DMA mappings, with optional low-bit permission flags.
- Internal helpers: `mlx5_dma_zalloc_coherent_node()`, `mlx5_alloc_db_pgdir()`, and `mlx5_alloc_db_from_pgdir()`.

## Control Flow

Fragment buffer allocation records requested size, computes page count, allocates a `struct mlx5_buf_list` array, then allocates each coherent fragment. The final fragment may be smaller than a page. Each DMA mapping is checked for alignment against `page_shift`; on failure or allocation error, previously allocated fragments are freed and `-ENOMEM` is returned.

Doorbell allocation locks `dev->priv.pgdir_mutex`, searches existing page directories for a free slot, and if none exists allocates a new page directory. A free bit marks an available slot; allocation clears the bit, computes CPU and DMA offsets by `cache_line_size()`, and zeros the two 32-bit doorbell words.

Doorbell free sets the slot bit again. If the page bitmap is full, meaning all slots are free, it frees the coherent page, removes the directory from `pgdir_list`, releases the bitmap, and frees the directory.

Physical address array filling iterates all fragments and stores `buf->frags[i].map | perm` as big-endian 64-bit entries. `mlx5_fill_page_frag_array()` is the zero-permission convenience wrapper.

## Dependencies

The file depends on coherent DMA allocation (`dma_alloc_coherent()` and `dma_free_coherent()`), NUMA node helpers (`dev_to_node()` and `set_dev_node()`), bitmaps, mutexes, lists, cache line sizing, and mlx5 core device accessors such as `mlx5_core_dma_dev()`.

It uses `dev->priv.alloc_mutex` to serialize temporary device-node changes during coherent allocation and `dev->priv.pgdir_mutex` plus `dev->priv.pgdir_list` for doorbell page management.

## Integration Points

The helpers are exported for use across mlx5 core, Ethernet queues, RDMA-facing code, and other subsystems that need firmware-visible buffers or doorbell records. Firmware command builders can use `mlx5_fill_page_frag_array*()` to populate PAS arrays.

The base mlx5 Makefile includes `alloc.o` in `mlx5_core-y`, so these helpers are present whenever the mlx5 core driver is built.

## Risks

Temporarily changing the DMA device's NUMA node is unusual and protected by `alloc_mutex`; callers must not bypass this helper if they rely on node-targeted coherent allocation. Fragment allocation failure cleanup always frees previous fragments as full pages, while the successful free path uses the original remaining size to free the last fragment at its actual size; changes here need care.

Doorbell slot accounting depends on cache-line size and bitmap semantics. A double free would set an already free bit and could later free a page still referenced by another `mlx5_db`. The permission helper only warns if high permission bits are set; it still writes `perm` into DMA addresses.

## Test and Build Signals

Build signals are compiler coverage of exported symbols and no missing mlx5 core declarations. Runtime signals include allocating and freeing small and multi-page fragment buffers, alignment warning absence, doorbell page reuse across many `mlx5_db_alloc_node()` calls, freeing the final slot and page, and PAS arrays matching DMA mappings in big-endian form.
