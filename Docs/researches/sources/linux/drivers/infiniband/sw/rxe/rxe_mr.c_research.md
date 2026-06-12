# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_mr.c

## Purpose
`rxe_mr.c` implements RXE memory region lifecycle and data movement: key generation, user/DMA/fast MR initialization, page mapping, MR copy, DMA descriptor advancement, persistent memory flush, atomic operations, lookup, invalidation, fast registration, and cleanup.

## Important APIs/Data Structures
Important functions include `rxe_get_next_key`, `mr_check_range`, `rxe_mr_init`, `rxe_mr_init_dma`, `rxe_mr_init_user`, `rxe_mr_init_fast`, `rxe_map_mr_sg`, `rxe_mr_copy`, `copy_data`, `rxe_flush_pmem_iova`, `rxe_mr_do_atomic_op`, `rxe_mr_do_atomic_write`, `advance_dma_data`, `lookup_mr`, `rxe_invalidate_mr`, `rxe_reg_fast_mr`, and `rxe_mr_cleanup`. Key structures are `struct rxe_mr`, `struct rxe_mr_page`, `struct rxe_dma_info`, `struct rxe_sge`, and MR state/type fields.

## Control Flow
MR initialization creates randomized low key bits, sets access, page size/mask/shift, and starts in invalid, valid DMA, or free fast-reg state. User MR setup pins memory with `ib_umem_get`, allocates page info, fills pages from the umem scatterlist, optionally validates persistent memory pages, and marks the MR valid. Fast MR mapping uses `ib_sg_to_pages` and `rxe_set_page`, supporting MR page sizes smaller or larger than `PAGE_SIZE`. Copy paths either map virtual DMA pages directly or validate IOVA range and copy through the page-info array or ODP helpers. `copy_data` walks WQE SGEs, looks up lkeys, copies data, and updates DMA cursor/residual state. Atomic operations validate state/range/alignment, map the page, serialize through `atomic_ops_lock`, and perform compare-swap, fetch-add, or atomic write. Invalidation and fast registration enforce state, PD, key, and MW-binding constraints.

## Dependencies
The file depends on RDMA umem and scatterlist mapping, persistent memory detection/flush APIs, RXE ODP helpers, RXE pool lookup/refcounting, Linux page mapping (`kmap_local_page`), random bytes, spinlocks, and RDMA access flags.

## Integration Points
Requester, responder, completer, QP, and MW code all use MR lookup/copy/atomic/invalidation helpers. User verbs create user MRs and fast MRs through verbs code outside this file. ODP integration is selected through `is_odp_mr` and config-dependent helpers.

## Risks
Memory registration is high risk: key validation, PD matching, state transitions, page-size conversion, and bounds checks must all be correct to preserve memory protection. Atomic operations use a global spinlock, which is simple but can bottleneck. Persistent memory access depends on correct page classification. Fast MR registration relies on userspace keeping IB MR keys synchronized with RXE private keys.

## Test/Build Signals
Signals include user MR registration/deregistration, DMA MR use, fast MR map/register/invalidate, local and remote read/write/atomic access checks, zero-length and out-of-range copy tests, page-size variations, ODP-enabled paths, persistent flush operations, and MW-bound MR invalidation rejection.
