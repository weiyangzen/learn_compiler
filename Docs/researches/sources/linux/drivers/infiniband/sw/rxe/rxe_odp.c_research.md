# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_odp.c

## Purpose
`rxe_odp.c` implements RXE support for on-demand paging memory regions. It maps user pages on access, handles MMU invalidations, copies to and from ODP-backed MRs, performs atomic and flush operations on mapped pages, and implements `advise_mr` prefetch behavior.

## Important APIs/Data Structures
- `rxe_odp_mr_init_user()` creates an `ib_umem_odp`, initializes MR fields, and registers `rxe_mn_ops`.
- `rxe_odp_mr_copy()` maps and copies a byte range between packet buffers and user pages.
- `rxe_odp_atomic_op()` and `rxe_odp_do_atomic_write()` implement ODP-backed atomic operations.
- `rxe_odp_flush_pmem_iova()` flushes persistent memory cache lines by IOVA.
- `rxe_ib_advise_mr()` handles prefetch, prefetch-write, and no-fault prefetch advice.
- `struct prefetch_mr_work` carries asynchronous prefetch fragments and MR references.

## Control Flow
MR registration calls `ib_umem_odp_get()` and snapshots the initial page state. Access paths call `rxe_odp_map_range_and_lock()`, which first checks existing PFNs under `umem_mutex`, faults missing pages through `ib_umem_odp_map_dma_and_lock()`, then leaves the mutex locked for the caller. Copy and atomic paths map pages with `kmap_local_page()`, operate over page offsets, and unlock after completion. MMU invalidation blocks when possible, updates the notifier sequence, and unmaps DMA pages. Prefetch can run synchronously for flush advice or asynchronously on `rxe_wq`.

## Dependencies
This file depends on HMM PFN APIs, RDMA ODP umem APIs, MMU interval notifiers, persistent memory cache flushing, RXE MR helpers, `atomic_ops_lock`, and the shared RXE workqueue.

## Integration Points
`rxe_verbs.c` calls `rxe_odp_mr_init_user()` for `IB_ACCESS_ON_DEMAND` user MR registration and exposes `rxe_ib_advise_mr()` through device ops. Responder paths use ODP copy, atomic, atomic-write, and flush helpers when executing remote operations on ODP MRs.

## Risks
The code has subtle locking: successful pagefault mapping returns with `umem_mutex` held and every caller must unlock on all paths. Range checks must match page array bounds. Atomics require 8-byte alignment, use a global lock for read-modify-write, and rely on valid HMM PFNs. Asynchronous prefetch holds MR refs and must release them even when individual fragments fail.

## Test/Build Signals
Build requires `CONFIG_INFINIBAND_ON_DEMAND_PAGING` and HMM-related support. Runtime validation should cover page faults, invalidation during access, read-only prefetch, write-permission failures, atomic alignment errors, persistent flush, and asynchronous prefetch cleanup.
