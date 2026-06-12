# Research: sources/linux/drivers/infiniband/sw/siw/siw_mem.h

## Purpose
`siw_mem.h` declares SIW memory-management helpers used by verbs, RX, TX, and QP flush paths. It also defines inline reference-release helpers and the chunked page-array layout used for pinned user memory.

## Important APIs/Data Structures
- Public prototypes include `siw_umem_get()`, `siw_umem_release()`, `siw_pbl_alloc()`, `siw_pbl_get_buffer()`, `siw_mem_id2obj()`, `siw_invalidate_stag()`, `siw_check_mem()`, `siw_check_sge()`, `siw_wqe_put_mem()`, `siw_mr_add_mem()`, `siw_mr_drop_mem()`, and `siw_free_mem()`.
- `siw_mem_put()` wraps `kref_put()` with `siw_free_mem()`.
- `siw_unref_mem_sgl()` releases a contiguous set of cached SGE memory references and nulls the caller's pointers.
- Page chunk constants define 512 pages per chunk via `CHUNK_SHIFT`, `PAGES_PER_CHUNK`, and related masks.
- `siw_get_upage()` maps a user virtual address within `struct siw_umem` to the pinned `struct page *`.

## Control Flow
Callers resolve or attach memory through the C implementations, cache `struct siw_mem *` references in active WQEs, and later release them through `siw_wqe_put_mem()` or `siw_unref_mem_sgl()`. RX and TX paths use `siw_get_upage()` to translate a registered virtual address into the backing page while copying or sending payload data.

## Dependencies
The header depends on SIW types from `siw.h`, RDMA access flags, kref semantics, and Linux page constants. Its inline page lookup assumes `struct siw_umem` was populated by `siw_umem_get()` into chunk arrays indexed by virtual address relative to `fp_addr`.

## Integration Points
`siw_verbs.c` uses the prototypes for MR lifecycle and SG mapping. `siw_qp_rx.c` uses `siw_check_sge()`, `siw_check_mem()`, and `siw_get_upage()` to place inbound payload. `siw_qp_tx.c` uses the same helpers to validate outbound SGEs and obtain pages for copy or zero-copy TX. `siw_qp.c` uses `siw_wqe_put_mem()` during queue flush.

## Risks
The inline chunk index math must match allocation in `siw_umem_get()`; off-by-one errors would return the wrong page or NULL. `siw_unref_mem_sgl()` stops at the first NULL, so callers must keep memory reference arrays densely populated from index zero. Any new opcode that holds memory references must be added to `siw_wqe_put_mem()` in the implementation or references can leak.

## Test/Build Signals
Build signals include all declarations matching `siw_mem.c` definitions. Runtime signals include correct page lookup across chunk boundaries, reference release after partial SG validation failure, correct handling of zero-length SGEs, and memory-leak checks after MR deregistration and QP error flushes.
