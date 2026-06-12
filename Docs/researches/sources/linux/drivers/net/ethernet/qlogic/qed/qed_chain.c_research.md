# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_chain.c

## Purpose
- Implements allocation, initialization, reset setup, and freeing of QED chain memory, which is the driver's generic DMA-backed ring/list abstraction.
- Supports three chain memory layouts: single page, next-pointer linked pages, and PBL-backed pages.

## Important APIs/Data Structures
- Public APIs are `qed_chain_alloc()` and `qed_chain_free()`.
- Core input is `struct qed_chain_init_params`, which supplies element size, intended use, chain mode, counter type, number of elements, page size, and optional external PBL table.
- Core state is `struct qed_chain`, populated with element sizing, usable/unusable elements per page, masks, page count, capacity, total size, DMA addresses, virtual addresses, and PBL metadata.
- Private helpers include `qed_chain_init()`, `qed_chain_init_next_ptr_elem()`, `qed_chain_init_mem()`, `qed_chain_alloc_sanity_check()`, and separate alloc/free helpers for next-pointer, single, and PBL modes.

## Control Flow
- `qed_chain_alloc()` defaults a missing page size to `QED_CHAIN_PAGE_SIZE`, computes page count from mode and requested elements, validates total chain size against the counter type, initializes the `qed_chain`, dispatches to the mode-specific allocator, and frees partial allocations on failure.
- Single mode allocates one coherent page, records virtual/physical base addresses, and resets the chain.
- Next-pointer mode allocates each page separately, links the previous page's reserved next element to the newly allocated page, and links the final page back to the first page.
- PBL mode allocates a virtual address table for software, optionally allocates a coherent PBL table if an external one was not supplied, then allocates each page and writes its physical address into the PBL table.
- `qed_chain_free()` dispatches by mode, frees pages and optional PBL memory, and clears the chain base address through `qed_chain_init_mem(chain, NULL, 0)`.

## Dependencies
- Includes Linux DMA mapping, public `linux/qed/qed_chain.h`, vmalloc, and `qed_dev_api.h`.
- Uses `dma_alloc_coherent()` and `dma_free_coherent()` for device-visible memory, `vzalloc()` and `vfree()` for software page tables, endian helpers for DMA register pairs/PBL entries, and overflow-safe `array_size()`.
- Depends on macros from `qed_chain.h` such as `ELEMS_PER_PAGE`, `USABLE_ELEMS_PER_PAGE`, `UNUSABLE_ELEMS_PER_PAGE`, `QED_CHAIN_PAGE_CNT`, chain modes, counter types, and `qed_chain_reset()`.

## Integration Points
- Built unconditionally into `qed.o` by the QED Makefile, making chain allocation available to core queues, completion rings, slowpath queues, and optional protocol features.
- Uses `struct qed_dev` only for access to `cdev->pdev->dev` and diagnostic logging through `DP_NOTICE()`.
- External PBL support lets callers supply firmware-visible PBL storage while still letting this file manage individual chain pages.

## Risks
- Allocation failure in PBL mode after `pp_addr_tbl` allocation but before PBL table allocation returns immediately; the caller's top-level failure path calls `qed_chain_free()`, so mode and partial state must be initialized correctly.
- Counter sanity checks validate actual rounded-up size, not requested element count, so caller expectations can differ when pages add usable capacity.
- Next-pointer mode relies on reserved unusable elements at the end of each page; incorrect `elem_size`, page size, or mode metadata would corrupt ring linkage.
- Free paths stop at the first missing virtual address, so partially initialized tables must maintain zeroed entries after the last valid page.

## Test/Build Signals
- Build validation requires all chain modes and counter types to compile through the public `qed_chain.h` interface.
- Runtime success signals include successful queue/ring allocation for single, next-pointer, and PBL users; correct producer/consumer wrap behavior after `qed_chain_reset()`; and no DMA leaks on failure unwind.
- Negative tests should cover zero-sized chains, counter overflows for U16/U32 chains, DMA allocation failures at each page, external PBL handling, and freeing partially allocated chains.
