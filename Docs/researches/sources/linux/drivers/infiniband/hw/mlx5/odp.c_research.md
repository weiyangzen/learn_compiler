# Research: sources/linux/drivers/infiniband/hw/mlx5/odp.c

## Purpose

`odp.c` implements mlx5 on-demand paging support. It manages ODP capabilities, ODP mkey lookup, mmu interval invalidation, implicit ODP child MRs, page-fault event queues, WQE/RDMA/memory page-fault resolution, dma-buf ODP faulting, and `advise_mr` prefetch.

## Important APIs/Data Structures

- `struct mlx5_pagefault` stores a parsed page-fault EQE, including committed bytes, token, subtype, and subtype-specific WQE, RDMA, or memory-fault fields.
- `mlx5_mn_ops` provides the `mmu_interval_notifier` invalidation callback.
- `mlx5_odp_populate_xlt()` fills UMR translation buffers either as MTT entries (`populate_mtt()`) or KSM indirect entries (`populate_ksm()`).
- `mlx5_ib_alloc_implicit_mr()` creates an implicit all-address-space ODP MR; `implicit_get_child_mr()` allocates per-range child MTT MRs; `mlx5_ib_free_odp_mr()` destroys implicit children and private null mkeys.
- `mlx5_ib_init_odp_mr()` and `mlx5_ib_init_dmabuf_mr()` initialize explicit ODP and dma-buf MRs by faulting/populating current translations.
- `find_odp_mkey()` looks up `dev->odp_mkeys` by base mkey and takes a refcount; `mlx5r_deref_odp_mkey()` and `mlx5r_deref_wait_odp_mkey()` release or wait on those references.
- Page-fault core helpers include `pagefault_mr()`, `pagefault_real_mr()`, `pagefault_implicit_mr()`, `pagefault_dmabuf_mr()`, `pagefault_single_data_segment()`, and `pagefault_data_segments()`.
- EQ management is implemented by `mlx5r_odp_create_eq()`, `mlx5_ib_odp_destroy_eq()`, `mlx5_ib_eq_pf_int()`, `mlx5_ib_eq_pf_process()`, and workqueue handlers.
- Prefetch uses `struct prefetch_mr_work`, `get_prefetchable_mr()`, `mlx5_ib_prefetch_sg_list()`, and `mlx5_ib_advise_mr_prefetch()`.

## Control Flow

Driver-wide ODP setup starts with `mlx5_ib_odp_init()`, which computes implicit-MR geometry from `TASK_SIZE`. Per-device setup calls `mlx5_ib_odp_init_one()`, fills capability bits from mlx5 ODP and UMR capabilities, registers the ODP `advise_mr` device op when supported, and initializes the ODP EQ mutex. Cleanup destroys the page-fault EQ if ODP was enabled.

Translation population is driven by UMR. For direct MTT MRs, `populate_mtt()` scans the ODP PFN list, maps valid HMM PFNs to DMA addresses, applies read/write bits, and increments `odp->npages`. For indirect implicit MRs, `populate_ksm()` writes child MR lkeys or a null mkey into KSM entries, with special zapping behavior for invalidation.

MMU invalidation enters `mlx5_ib_invalidate_range()`. The callback requires a blockable notifier, locks `umem_mutex`, records the notifier sequence, computes the intersection with the MR, zaps valid MTT ranges with atomic UMR updates, updates ODP stats, unmaps DMA pages, and schedules destruction of unused implicit children once their mapped page count reaches zero.

Explicit ODP page faults call `pagefault_real_mr()`: map and lock requested pages with the needed write access, update hardware translations through `mlx5r_umr_update_xlt()`, unlock `umem_mutex`, update byte accounting, and return the number of base pages mapped. Implicit ODP faults call `pagefault_implicit_mr()`, which creates or references child MTT MRs for each implicit-MR chunk, faults each child, then updates the parent KSM table if new children were installed. dma-buf faults call `pagefault_dmabuf_mr()`, map pages under the dma-buf reservation lock, choose a page size, update regular or data-direct translations, and restore the previous page shift on failure.

Hardware page-fault EQEs are processed by `mlx5_ib_eq_pf_process()`, which allocates a `mlx5_pagefault` from a mempool, parses RDMA, WQE, or memory-fault fields, and queues high-priority work. `mlx5_ib_pfault()` dispatches WQE faults to `mlx5_ib_mr_wqe_pfault_handler()`, RDMA faults to `mlx5_ib_mr_rdma_pfault_handler()`, and memory-scheme faults to `mlx5_ib_mr_memory_pfault_handler()`. Each handler maps enough memory for forward progress, then resumes the hardware page fault with success or error through `mlx5_ib_page_fault_resume()`.

WQE faults hold the QP/SRQ resource, read the offending WQE into a temporary page, skip transport-specific headers, parse data segments, and fault each ODP lkey. RDMA faults fault the rkey range and may prefetch more bytes when the hardware did not report the full operation length. Memory faults find the mkey, account for implicit-child and null-mkey cases, try the requested prefetch window, fall back to the demanded byte range, and resume only on the last event in a series.

`mlx5_ib_advise_mr_prefetch()` implements verbs prefetch. FLUSH mode resolves SGEs synchronously; otherwise it stores referenced MRs and SGE ranges in `prefetch_mr_work`, takes mkey references, and queues work on the system workqueue.

## Dependencies

The file depends on RDMA ODP umem APIs, HMM PFN and DMA mapping, dma-buf reservation locking, PCI peer-to-peer DMA mapping state, mlx5 EQ creation/enabling, mlx5 core resource lookup for QPs/SRQs, mlx5 UMR update helpers, WQE reading helpers, and driver-local MR/QP/SRQ structures. It shares MR creation, deregistration, mkey caching, and prefetch entry points with `mr.c`.

## Integration Points

- `mr.c` calls `mlx5r_odp_create_eq()`, `mlx5_ib_alloc_implicit_mr()`, `mlx5_ib_init_odp_mr()`, `mlx5_ib_init_dmabuf_mr()`, `mlx5_ib_free_odp_mr()`, and `mlx5_ib_advise_mr_prefetch()` for ODP-backed MR lifecycle.
- ODP mkeys are stored in `dev->odp_mkeys` so page-fault handlers can resolve lkeys, rkeys, MWs, indirect DEVX mkeys, implicit child MRs, and private null mkeys.
- The MMU interval notifier connects CPU virtual-memory invalidation to hardware translation zapping and DMA unmapping.
- The page-fault EQ connects mlx5 hardware page-fault events to kernel workqueue handlers and hardware resume commands.
- UMR callbacks use `mlx5_odp_populate_xlt()` to materialize the translation contents that fault, invalidation, and implicit-MR operations request.
- The verbs `advise_mr` path is wired by `mlx5_ib_odp_init_one()` and implemented by prefetch helpers in this file.

## Risks

- Locking and lifetime are subtle around `umem_mutex`, `implicit_children` xarray, `odp_mkeys` xarray, mkey refcounts, page-fault work, and MR deregistration. The comments describe intentionally weak ordering for implicit children; changes must preserve the update-then-lock synchronization rule.
- `pagefault_real_mr()` unlocks `umem_mutex` after UMR update; callers must only call it in contexts where the ODP map function has locked that mutex.
- Invalidation batching zaps only ranges with valid PFNs and uses alignment heuristics. Boundary mistakes can leave stale DMA mappings or over-zap translations.
- Memory-fault resume semantics differ from WQE/RDMA faults because only events marked LAST receive a resume command on success.
- `find_odp_mkey()` accepts exact-key matches for MRs but base-key matches for MW and indirect DEVX mkeys; incorrect type or key matching can fault the wrong object or reject a valid indirection.
- dma-buf page-size changes and data-direct KSM updates have rollback only for `page_shift`; other partially updated hardware or mapped-page state must be handled by the called UMR/dma-buf helpers.
- Asynchronous prefetch holds mkey references but still races with invalidation and deregistration; failure paths must always dereference every captured MR.

## Test/Build Signals

- Build coverage requires ODP, HMM, dma-buf, mlx5 EQ, UMR, QP/SRQ WQE-read helpers, and workqueue/mempool support.
- Capability tests should cover devices without page-granular support, without UMR load-PAS support, without implicit-ODP prerequisites, and with/without memory-scheme page faults.
- Fault tests should cover explicit ODP read/write faults, permission downgrade, snapshot/no-fault prefetch, implicit MR child creation and reuse, implicit child destruction after invalidation, dma-buf page faults, and data-direct dma-buf faults.
- EQ tests should exercise RDMA, WQE requestor, WQE responder RQ, SRQ, memory-scheme events, unknown event subtypes, mempool exhaustion rescheduling, and resume-with-error paths.
- Race tests should target invalidate-versus-page-fault, deregister-versus-page-fault, prefetch-versus-deregister, child creation races for the same implicit index, and dma-buf invalidation while faults are active.
- Accounting and diagnostics should verify ODP stats updates, `bytes_mapped`/`bytes_committed` behavior, mkey refcount balance, and absence of leaked child MRs or null mkeys.
