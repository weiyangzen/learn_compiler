# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/pvrdma_misc.c

## Purpose
This file provides shared PVRDMA utility logic: two-level page-directory allocation/population/cleanup and conversions between PVRDMA-specific structures and RDMA core structures.

## Important APIs/Data Structures
Page-directory APIs are `pvrdma_page_dir_init()`, `pvrdma_page_dir_cleanup()`, `pvrdma_page_dir_insert_dma()`, `pvrdma_page_dir_insert_umem()`, `pvrdma_page_dir_get_dma()`, and `pvrdma_page_dir_insert_page_list()`. Conversion APIs include QP cap, GID, global route, address-handle attribute, and GID type transformations. `struct pvrdma_page_dir` stores a DMA directory page, DMA table pages, optional allocated data pages, and counts.

## Control Flow
`pvrdma_page_dir_init()` allocates one coherent directory page, enough coherent table pages for the requested page count, and optionally coherent data pages; allocated pages are inserted into the tables. Cleanup frees allocated pages, table pages, and directory memory in reverse. Insert helpers either write direct DMA addresses, iterate `ib_umem` DMA blocks, or copy a page list into the directory. Conversion helpers copy fields between ABI and RDMA core structs.

## Dependencies
It depends on coherent DMA APIs, RDMA umem block iterators, page-directory constants from `pvrdma_dev_api.h`, and RDMA AH accessors.

## Integration Points
CQ, QP, SRQ, MR, and device event rings all use page directories to describe memory to the device. QP and query paths use conversion helpers when translating attributes.

## Risks
The page-directory scheme assumes `npages` is within `PVRDMA_PAGE_DIR_MAX_PAGES` and that inserted page counts match command `nchunks`. Cleanup depends on table entries containing the DMA addresses used to free allocated pages.

## Test/Build Signals
Runtime signals include successful creation of all objects requiring page directories, DMA mapping correctness for user memory, and clean teardown. Unit-style validation would exercise boundary page counts, `umem` insertion offsets, and conversion round trips.
