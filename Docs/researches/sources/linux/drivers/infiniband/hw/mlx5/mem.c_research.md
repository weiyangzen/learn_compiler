# Research: sources/linux/drivers/infiniband/hw/mlx5/mem.c

## Purpose

`mem.c` provides shared memory-registration helpers for mlx5 RDMA. It fills physical address segment arrays from RDMA umems and selects page sizes plus quantized page offsets for mlx5 command mailboxes that cannot represent arbitrary offsets directly.

## Important APIs and Data Structures

- `mlx5_ib_populate_pas()` writes DMA block addresses plus access flags into a big-endian PAS array.
- `__mlx5_umem_find_best_quantized_pgoff()` chooses a page size and quantized page offset that fit a mlx5 mailbox field.
- The public macros in `mlx5_ib.h`, such as `mlx5_umem_find_best_quantized_pgoff()` and `mlx5_umem_find_best_cq_quantized_pgoff()`, wrap the lower-level helper with field-size-derived bitmaps.
- `struct ib_block_iter` is used to iterate DMA blocks from an `ib_umem`.

## Control Flow

`mlx5_ib_populate_pas()` walks each DMA block of `umem` using `rdma_umem_for_each_dma_block()`, ORs the DMA address with requested access flags, converts to big endian, and advances the PAS pointer. The caller is responsible for providing enough entries for `ib_umem_num_dma_blocks()`.

`__mlx5_umem_find_best_quantized_pgoff()` first asks RDMA core for the best page size matching the supplied page-size bitmap and pgoff bitmask. It computes the DMA offset at that page size, then repeatedly halves the page size until the mailbox's quantized offset field can represent the offset. It rejects page sizes outside the allowed bitmap and returns the quantized offset through an output pointer.

## Dependencies

The file includes RDMA umem ODP and iterator headers plus `mlx5_ib.h`. It depends on `rdma_umem_for_each_dma_block()`, `rdma_block_iter_dma_address()`, `ib_umem_find_best_pgoff()`, and `ib_umem_dma_offset()`.

## Integration Points

Memory registration, CQ creation, QP creation, WQ creation, and related mlx5 command builders use these helpers through declarations and macros in `mlx5_ib.h`. PAS population is the common bridge from RDMA-core umem DMA layout to mlx5 firmware memory-key or queue buffer command input.

## Risks

PAS callers must size the destination array correctly and supply access flags already encoded for mlx5. The quantized-offset loop assumes halving page size will eventually make the offset representable once page size falls below the scale; invalid scale or bitmap combinations could still lead to a zero return. A returned page size of 0 signals that the memory layout cannot be represented and must be handled by callers.

## Test and Build Signals

Build signals are the exported prototypes in `mlx5_ib.h` matching these definitions. Unit-style coverage should exercise aligned and unaligned umems, multiple page-size bitmaps, offset fields too small for the initial best page size, and rejection when no allowed page size remains. Integration tests are successful user MR/CQ/QP/WQ creation with varied buffer alignments and page sizes.
