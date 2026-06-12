# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/icm.c

## Purpose

`icm.c` manages mlx4 ICM memory allocation and firmware mapping. ICM backs firmware-visible object tables such as QP, CQ, SRQ, MPT, MTT, EQC, and related contexts. The file allocates pages or coherent buffers in chunks, maps/unmaps them through firmware commands, and provides demand-loaded table chunk reference management.

## Important APIs/Data Structures

- `mlx4_alloc_icm()` and `mlx4_free_icm()` allocate and release `struct mlx4_icm` lists composed of `struct mlx4_icm_chunk` entries.
- `mlx4_MAP_ICM_AUX()` and `mlx4_UNMAP_ICM_AUX()` map/unmap auxiliary ICM through firmware commands.
- `mlx4_table_get()` and `mlx4_table_put()` demand-map a table chunk for an object index and refcount it.
- `mlx4_table_get_range()` and `mlx4_table_put_range()` operate over chunk-aligned object ranges.
- `mlx4_table_find()` locates the CPU and optional DMA address for a lowmem table object.
- `mlx4_init_icm_table()` creates a `struct mlx4_icm_table`, preallocates reserved chunks, maps them, and pins them with a reference.
- `mlx4_cleanup_icm_table()` unmaps and frees all allocated chunks.

## Control Flow

`mlx4_alloc_icm()` creates an ICM container, then repeatedly allocates the largest possible page order up to 256 KiB while not exceeding the requested page count. It groups allocations into `MLX4_ICM_CHUNK_LEN` scatterlist/coherent entries. Non-coherent chunks are DMA-mapped once full or at the end; coherent chunks store DMA addresses directly.

Table initialization computes objects per 256 KiB table chunk, allocates the table's ICM pointer array, initializes metadata and mutex, then preallocates every chunk that intersects the reserved firmware-object range. Each reserved chunk is mapped at `virt + i * MLX4_TABLE_CHUNK_SIZE` and given a permanent refcount.

`mlx4_table_get()` maps an object index to its chunk slot, locks the table, increments an existing chunk refcount or allocates/maps a new chunk, then unlocks. `mlx4_table_put()` decrements the chunk refcount; when it reaches zero, it issues UNMAP_ICM for the chunk's virtual range, frees the ICM memory, and clears the slot.

`mlx4_table_find()` is a lowmem-only lookup that walks chunk entries to find the object offset, accounts for DMA segment lengths that may be merged by DMA mapping, and returns a CPU address plus optional DMA handle.

## Dependencies

This file depends on Linux page allocation, scatterlist, DMA mapping, coherent DMA allocation, mutexes, and list handling. It depends on `mlx4.h` for `struct mlx4_icm_table` and device state, `icm.h` for ICM types/iterators, and `fw.h`/`mlx4_map_cmd()` for firmware mapping commands.

## Integration Points

- Firmware setup uses ICM tables to back device resource tables sized from `struct mlx4_dev_cap`.
- `fw.c` provides `mlx4_map_cmd()`, which consumes the ICM iterator interface to send MAP_ICM batches.
- Resource allocators call `mlx4_table_get()` before using object contexts and `mlx4_table_put()` after release.
- Lowmem/coherent tables can be inspected or initialized through `mlx4_table_find()`.

## Risks

- Allocation fallback changes page order after failures; error handling must free all partially allocated and mapped pages.
- Non-coherent chunks rely on `dma_map_sg()` returning nonzero and may merge entries; `mlx4_table_find()` accounts for merging but assumes mappings never split pages.
- Refcounting under `table->mutex` is the guard against premature unmap; missing get/put pairing can leak firmware mappings or free active contexts.
- Reserved chunks are permanently referenced, so cleanup must still unmap/free them at table teardown.
- `mlx4_table_put()` assumes the target chunk exists and has a positive refcount.

## Test/Build Signals

Build coverage requires mlx4 core with ICM table users. Runtime validation includes successful HCA initialization after table setup, no MAP_ICM/UNMAP_ICM firmware failures, stable resource allocation/release under QP/CQ/SRQ/MR churn, no DMA mapping failures under memory pressure, correct cleanup on probe failure, and memory-leak checks around table get/put stress.
