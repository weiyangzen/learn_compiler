# Research: sources/linux/mm/dmapool_test.c

## Purpose

`dmapool_test.c` is a loadable module that exercises and times the DMA pool allocator across several size/alignment/boundary combinations. It repeatedly allocates and frees many pool blocks from a synthetic device to provide a basic functional and timing signal for `dmapool.c`.

## Important APIs/Data Structures

- `struct dma_pool_pair` stores the CPU virtual pointer and DMA address returned by one allocation.
- `struct dmapool_parms` describes one test pool's object size, alignment, and boundary.
- `pool_parms[]` defines fixed test cases from 16-byte blocks through 4096-byte blocks plus a non-power-of-two size with a 4096-byte boundary.
- `nr_blocks()` scales the number of blocks per test by page size while clamping between 1024 and 8192.
- `dmapool_test_alloc()` allocates all requested blocks and then frees them, cleaning up partial allocation on failure.
- `dmapool_test_block()` creates one pool, runs `NR_TESTS` allocation/free rounds, measures elapsed microseconds, and prints a result line.
- `dmapool_checks()` registers a synthetic device, sets DMA ops/mask, and runs all parameter cases.

## Control Flow

Module initialization names and registers `test_dev`, assigns an empty release callback, clears DMA ops, configures a 64-bit DMA mask, and then loops over `pool_parms[]`. For each case it allocates an array of allocation records, creates the DMA pool, records start time, performs 100 rounds of bulk allocate/free, conditionally reschedules, records end time, prints timing, destroys the pool, and frees the record array.

Failure paths unwind the pool, allocation array, device registration, and device reference. The module exit callback is empty because all work is performed during initialization.

## Dependencies

This test depends on the device model, DMA mapping APIs, DMA pool public API, module initialization infrastructure, `ktime_get()` timing, and allocator helpers such as `kzalloc_objs()`.

## Integration Points

The module is a direct consumer of the `dma_pool_create()`, `dma_pool_alloc()`, `dma_pool_free()`, and `dma_pool_destroy()` APIs implemented in `dmapool.c`. It also exercises device DMA mask setup because coherent DMA allocation requires a DMA-capable device context.

## Risks

The test is a timing microbenchmark, not a complete correctness suite. It does not verify block contents, alignment, or boundary crossing explicitly, and it uses a synthetic device with minimal setup. The global `pool` and `test_dev` make the module single-instance by construction. Device release is assigned after `device_register()`, which is unusual and worth preserving carefully if this code is changed.

## Test/Build Signals

Successful module load prints one `dmapool test:` line per parameter set with size, alignment, block count, and elapsed microseconds. Failures return negative errno from module initialization and print registration or DMA mask setup failures. Compilation depends on module support and availability of DMA pool APIs.
