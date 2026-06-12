# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/pvrdma_mr.c

## Purpose
This file implements PVRDMA memory-region verbs: DMA MR creation, user MR registration, fast-register MR allocation, deregistration, and scatter-gather mapping for fast registration.

## Important APIs/Data Structures
Public APIs are `pvrdma_get_dma_mr()`, `pvrdma_reg_user_mr()`, `pvrdma_alloc_mr()`, `pvrdma_dereg_mr()`, and `pvrdma_map_mr_sg()`. It uses `struct pvrdma_user_mr` for the RDMA core `ib_mr`, user memory, PVRDMA MR metadata, page directory, page list, max pages, and page shift.

## Control Flow
DMA MR creation allows only local-write access, sends `PVRDMA_CMD_CREATE_MR` with `PVRDMA_MR_FLAG_DMA`, and stores returned handle/lkey/rkey. User registration pins umem, validates length and page count, creates a page directory from umem DMA blocks, posts `CREATE_MR`, and records keys. Fast-register allocation allocates a page-list array and page directory, creates a device MR with `PVRDMA_MR_FLAG_FRMR`, and initializes limits. Deregistration posts `DESTROY_MR`, cleans the page directory, releases umem, and frees buffers. SG mapping resets `npages` and lets `ib_sg_to_pages()` fill `mr->pages`.

## Dependencies
It depends on RDMA umem, scatterlist helpers, command posting, page-directory utilities, PVRDMA MR command layouts, and PD handles from `pvrdma_verbs.c`.

## Integration Points
QP send fast-reg work requests use the page list and page directory populated here. RDMA core calls these through the device ops registered in `pvrdma_main.c`.

## Risks
DMA MRs reject most access flags. User MRs require valid DMA block counts and device max size. `pvrdma_map_mr_sg()` only fills the software page list; the fast-reg WQE later inserts it into the page directory, so ordering with post-send matters.

## Test/Build Signals
Signals include successful `ib_reg_mr()`, `ib_dereg_mr()`, fast-register work requests, and expected errors for zero length, oversized regions, unsupported DMA handles, and too many fast-reg pages.
