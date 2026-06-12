# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/icm.h

## Purpose

`icm.h` defines mlx4 ICM memory container types, chunk sizing, iterator helpers, and table-management prototypes. It is the shared interface between ICM allocation code and firmware mapping code.

## Important APIs/Data Structures

- `MLX4_ICM_CHUNK_LEN` sizes each ICM chunk so the chunk structure remains compact while holding either scatterlist entries or coherent buffer records.
- `MLX4_ICM_PAGE_SHIFT` and `MLX4_ICM_PAGE_SIZE` define the firmware ICM page granularity.
- `struct mlx4_icm_buf` stores coherent CPU address, size, and DMA address.
- `struct mlx4_icm_chunk` contains list linkage, page/scatter-gather counts, coherent flag, and either scatterlist or coherent-buffer arrays.
- `struct mlx4_icm` owns a list of chunks and a table refcount.
- `struct mlx4_icm_iter` tracks an ICM, current chunk, and current page index for firmware mapping.
- Inline helpers `mlx4_icm_first()`, `mlx4_icm_last()`, `mlx4_icm_next()`, `mlx4_icm_addr()`, and `mlx4_icm_size()` expose iteration over DMA segments.

## Control Flow

The inline iterator starts at the first chunk or marks iteration complete for an empty list. `mlx4_icm_next()` advances within the current chunk by `nsg` entries and moves to the next list entry when the chunk is exhausted. Address and size helpers branch on `chunk->coherent` to read either coherent-buffer metadata or scatterlist DMA metadata.

## Dependencies

The header includes Linux list, PCI, and mutex headers and forward-declares `struct mlx4_dev`. It depends on scatterlist definitions through users of `struct scatterlist` in the chunk union. The table API depends on `struct mlx4_icm_table`, defined in mlx4 core headers.

## Integration Points

- `icm.c` implements allocation, freeing, table get/put, range get/put, table lookup, initialization, and cleanup declared here.
- `fw.c` uses the iterator helpers in `mlx4_map_cmd()` to build firmware MAP_ICM/MAP_FA mailbox entries.
- Resource table users include this interface indirectly through table management helpers.

## Risks

- Iterator correctness depends on `nsg` being initialized for both coherent and non-coherent chunks.
- `mlx4_icm_next()` assumes it is not called after `mlx4_icm_last()`; callers must guard loop termination.
- Address/size helpers are only valid after DMA mapping or coherent allocation populated the relevant union fields.
- The chunk union means coherent and scatterlist views must never be mixed for the same chunk.

## Test/Build Signals

Compile signals include successful builds of both `icm.c` and firmware mapping code. Runtime validation is indirect through successful ICM map/unmap operations, correct MAP_ICM page lists, and stable resource table behavior under allocation/release stress.
