# Research: sources/linux/drivers/infiniband/hw/bng_re/bng_res.c

## Purpose

This file implements low-level DMA resource allocation for `bng_re`: firmware stats DMA memory and hardware queue page-buffer-list (PBL) allocation/free. It builds direct, one-level, or two-level PBL layouts used by command/completion queues and other hardware queues.

## Important APIs/Data Structures

- `bng_re_alloc_stats_ctx_mem()` allocates coherent DMA memory sized by `chip_ctx->hw_stats_size`.
- `bng_re_free_stats_ctx_mem()` frees stats DMA memory and resets the stats context.
- `bng_re_alloc_init_hwq()` allocates and initializes a `struct bng_re_hwq` based on `struct bng_re_hwq_attr`.
- `bng_re_free_hwq()` frees all PBL levels and resets queue state.
- Internal `bng_alloc_pbl()` allocates arrays of virtual page pointers and DMA addresses, then allocates coherent DMA pages.
- Internal `bng_free_pbl()` frees each coherent page and the vmalloc pointer arrays.
- PBL levels are selected from `BNG_PBL_LVL_0`, `BNG_PBL_LVL_1`, and `BNG_PBL_LVL_2`; queue PTE flags include valid, last, and next-to-last markers.

## Control Flow

Stats allocation zeroes the context, sets an invalid firmware ID, stores the firmware-provided stats size, and allocates coherent DMA memory. Stats free releases DMA memory if present, clears the structure, and restores `fw_id` to `-1`.

HWQ allocation rounds requested depth and stride up to powers of two, computes required pages, and chooses a PBL topology. A single page uses level 0 directly. Up to 512 pages uses one indirection level: a PBL page at level 0 points to data/PTE pages at level 1. More than 512 pages uses two levels: a level-0 PDE page points to level-1 PBL pages, which point to level-2 data/PTE pages. Queue-type allocations mark last and next-to-last PTEs. After allocation, the function initializes producer/consumer indices, queue depth, element size, entries per page, direct virtual/DMA pointers, and the spinlock.

On any allocation failure, `bng_re_free_hwq()` unwinds already allocated PBL levels.

## Dependencies

The file depends on coherent DMA allocation, vmalloc arrays, PCI device handles, page size constants, scatter/user memory headers, BNGE HSI flags such as `PTU_PTE_VALID`, and local resource definitions from `bng_res.h`.

## Integration Points

`bng_fw.c` uses `bng_re_alloc_init_hwq()` for CREQ and CMDQ allocation and `bng_re_free_hwq()` during firmware-channel cleanup. `bng_dev.c` uses stats allocation/free around firmware stats context HWRM commands. Inline helpers in `bng_res.h` use the initialized HWQ fields for queue entry lookup, doorbell ring construction, and consumer advancement.

## Risks

Queue sizing and PBL topology are sensitive to page counts, power-of-two rounding, and firmware PTE flag semantics. `nopte` handling changes which PBL level is exposed through `hwq->pbl_ptr`; callers must understand whether pages or page tables are addressable. Free logic depends on `hwq->level` and `max_elements` being valid; corrupted initialization state can skip cleanup. Coherent DMA allocation failures can occur under memory pressure, and partial allocation cleanup must remain exact.

## Test/Build Signals

Build signals include successful compilation against DMA, vmalloc, and HSI definitions. Runtime validation includes successful firmware queue allocation in probe, correct CREQ/CMDQ operation, no DMA leaks on failure/remove, and queue entry access through `bng_re_get_qe()` without page indexing faults.
