# Research: sources/linux/drivers/infiniband/core/iter.c

## Purpose

`iter.c` implements the low-level scatterlist block iterator exported by RDMA core. It lets drivers walk DMA-mapped scatterlist data in fixed-size blocks chosen by a page-size-like granularity.

## Important APIs/Data Structures

- `__rdma_block_iter_start()` initializes `struct ib_block_iter` with a scatterlist, entry count, and block size.
- `__rdma_block_iter_next()` advances to the next block and updates iterator internals such as `__dma_addr`, `__sg`, `__sg_nents`, and `__sg_advance`.
- `struct ib_block_iter` is defined in `<rdma/iter.h>` and carries private iteration state for RDMA helpers.

## Control Flow

The start function clears the iterator, stores the scatterlist pointer and number of entries, and records the block size as the bit index returned by `__fls(pgsz)`. Each call to `__rdma_block_iter_next()` stops if no entries remain, computes the current DMA address plus scatterlist advance, finds the offset into the current block, and calculates the delta needed to reach the next block boundary.

The next function then consumes one or more scatterlist entries while their remaining DMA lengths fit inside the delta. It advances to `sg_next()`, decrements the entry count, and resets per-entry advance as needed. Finally it adds the remaining delta to `__sg_advance` and returns true.

## Dependencies

The file depends on Linux export support and RDMA iterator definitions. It uses scatterlist DMA helpers such as `sg_dma_address()`, `sg_dma_len()`, and `sg_next()`, plus bit helpers `BIT_ULL()` and `__fls()`.

## Integration Points

- RDMA drivers and core mapping helpers use these exported symbols through higher-level iterator macros or wrappers in `<rdma/iter.h>`.
- The iterator assumes the scatterlist has already been DMA-mapped and that the caller-provided block size is suitable for device memory registration or DMA segment handling.

## Risks

- `pgsz` must be a valid nonzero power-of-two-like block size for `__fls()` and boundary math to make sense.
- The function subtracts `__sg_advance` from `sg_dma_len()` and assumes iterator state remains internally consistent.
- It returns true after calculating a block even if the loop consumed all scatterlist entries exactly at a boundary; callers must follow the public iterator contract rather than infer remaining entries directly.

## Test/Build Signals

- Build coverage is small and tied to `<rdma/iter.h>`.
- Useful tests include scatterlists with one segment, multiple segments shorter than a block, segments spanning several blocks, unaligned DMA addresses, and exact-boundary end conditions.
