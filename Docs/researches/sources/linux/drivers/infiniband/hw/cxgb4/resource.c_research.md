# Research: sources/linux/drivers/infiniband/hw/cxgb4/resource.c

## Purpose
`resource.c` provides cxgb4 RDMA resource allocation for TPT/STAG IDs, QP/CQ queue IDs, PD IDs, SRQ table IDs, PBL memory, RQT memory, and on-chip QP memory. It centralizes ID-table and hardware-memory-pool management used by QP, CQ, MR, PD, and SRQ paths.

## Important APIs/Data Structures
- `c4iw_init_resource()` initializes TPT, QID, PDID, and SRQ ID tables.
- `c4iw_get_resource()` and `c4iw_put_resource()` wrap generic cxgb4 ID allocation/freeing and return zero on exhaustion.
- `c4iw_get_cqid()`, `c4iw_put_cqid()`, `c4iw_get_qpid()`, and `c4iw_put_qpid()` manage QID allocation with per-ucontext free lists for QP/CQ IDs that share doorbell/GTS page groups.
- `c4iw_pblpool_*()`, `c4iw_rqtpool_*()`, and `c4iw_ocqp_pool_*()` manage Linux `gen_pool` ranges for PBL, RQT, and on-chip QP memory.
- `c4iw_alloc_srq_idx()` and `c4iw_free_srq_idx()` allocate SRQ hardware indices.

## Control Flow
Initialization allocates power-of-two ID tables, then `c4iw_init_qid_table()` seeds only qids aligned to the adapter `qpmask` grouping. QID allocation first consumes a per-ucontext list; if empty, it allocates a base QID from the global table and populates sibling IDs into both CQ and QP lists because the group maps to one doorbell/GTS page. Pool creation functions create a `gen_pool`, add hardware address ranges from `rdev->lldi.vr`, and shrink chunks when `gen_pool_add()` fails. Allocation/free calls update statistics under `rdev->stats.lock`, and PBL/RQT pools use krefs so destroy waits until outstanding allocations are released.

## Dependencies
This file depends on ID table helpers and `struct c4iw_rdev` definitions from `iw_cxgb4.h`, Linux `genalloc`, mutex-protected ucontext QID lists, and low-level virtual-resource ranges in `rdev->lldi.vr`. It is consumed by QP/SRQ creation, CQ creation, MR registration, and PD allocation.

## Integration Points
`provider.c` uses the PD ID allocator. `qp.c` uses QID, RQT, SRQ index, and OCQP allocators. MR code uses PBL allocation. CQ code uses CQ QIDs. Driver initialization must call the create/init functions before verbs objects are created and must call destroy functions after all objects are drained.

## Risks
Partial population of per-ucontext QID lists can leak group accounting if memory allocation fails midway. Stats `qid.cur` grows by qid group size on fresh allocation but `put_qpid()`/`put_cqid()` only returns IDs to context lists, so global accounting assumes grouped reuse rather than immediate global release. Pool create loops tolerate failing to add all chunks once chunks become small, which may reduce available hardware memory without failing initialization. Kref destruction requires matching frees before pool destroy completion.

## Test/Build Signals
Build coverage requires `gen_pool` and cxgb4 ID helpers. Runtime signals include successful driver init with valid virtual resource ranges, repeated QP/CQ/MR/SRQ create-destroy cycles, exhaustion tests for qids/PBL/RQT/SRQ IDs, and stats validation for current/max/fail counters. Error injection around `kmalloc_obj()` during grouped QID allocation would be valuable.
