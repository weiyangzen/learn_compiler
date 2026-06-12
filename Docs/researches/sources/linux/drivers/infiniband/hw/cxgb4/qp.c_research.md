# Research: sources/linux/drivers/infiniband/hw/cxgb4/qp.c

## Purpose
`qp.c` implements cxgb4 queue-pair and shared-receive-queue lifecycle, work request construction, doorbell ringing, QP state transitions, RDMA init/fini/terminate firmware messages, flush/drain behavior, and user mmap exposure for QP/SRQ queues and doorbells.

## Important APIs/Data Structures
- Module parameters `db_delay_usecs`, `ocqp_support`, `db_fc_threshold`, `db_coalescing_threshold`, and `max_fr_immd` tune doorbell and on-chip SQ behavior.
- `struct c4iw_qp` owns `struct t4_wq`, QP state attributes, endpoint association, locks, wait queues, refcounting, and optional SRQ binding.
- `create_qp()` allocates SQ/RQ QIDs, software queue shadow arrays, RQT memory, host or on-chip SQ memory, RQ DMA memory, BAR2 doorbells, and firmware RI resource entries.
- `c4iw_create_qp()` validates RDMA core attributes, sizes queues, invokes `create_qp()`, installs the QP in `rhp->qps`, and exports mmap keys to userspace.
- `c4iw_post_send()`, `c4iw_post_receive()`, and `c4iw_post_srq_recv()` translate IB WRs into Chelsio firmware WQEs.
- `c4iw_modify_qp()` implements the cxgb4 QP state machine across IDLE, RTS, CLOSING, TERMINATE, and ERROR.
- SRQ APIs include `c4iw_create_srq()`, `c4iw_modify_srq()`, `c4iw_destroy_srq()`, and `c4iw_copy_wr_to_srq()`.

## Control Flow
QP creation starts with RDMA core validation, CQ lookup, WR depth normalization, work wait allocation, hardware queue memory sizing, and firmware resource creation. Userspace QPs receive mmap keys for SQ/RQ memory, doorbell/GTS pages, and MA sync when on-chip SQ is used. Posting send WRs locks the QP, checks flush state and SQ availability, optionally folds an NVMe-oF WRITE plus SEND chain into a `fw_ri_rdma_write_cmpl_wr`, builds firmware WR formats for SEND, WRITE, READ, REG_MR, and LOCAL_INV, updates software SQ tracking, advances producer indices, and rings SQ doorbells directly or through DB flow-control. Receive posting builds receive WQEs, records WR IDs in software RQ state, advances RQ indices, and rings RQ doorbells. QP transition to RTS associates an endpoint, references it, and sends `FW_RI_TYPE_INIT`; closing sends `FW_RI_TYPE_FINI`; error paths mark queues in error, flush CQs/SQ/RQ, disconnect endpoints, and wake waiters.

## Dependencies
The file relies on `t4.h` queue primitives, `t4fw_ri_api.h` firmware layout definitions, resource allocators in `resource.c`, CQ flush/poll helpers from other cxgb4 files, endpoint/CM helpers exposed through `iw_cxgb4.h`, and low-level adapter features in `rdev.lldi`. It uses Linux xarray locking for QP lookup and global DB flow-control lists, DMA coherent allocation, sk_buffs for firmware WR submission, and RDMA core WR structures.

## Integration Points
Provider callbacks in `provider.c` call these APIs for QP/SRQ create, destroy, modify, query, post send, post receive, and SRQ receive. CM code drives `c4iw_modify_qp()` with endpoint handles and MPA attributes. Completion processing consumes the software queue metadata populated here. User verbs libraries depend on the mmap response fields set by `c4iw_create_qp()` and `c4iw_create_srq()`.

## Risks
Queue index arithmetic and wrap handling are high risk because hardware queues use 64-byte slots while software queues count WR entries. The optimized WRITE_CMPL path deliberately represents one firmware WR as two software SQ entries, so completion handling must preserve that contract. Error handling crosses QP locks, CQ locks, endpoint refs, and wakeups; missing a reference or unlock could leak endpoints or race destruction. Userspace QPs require BAR2 availability, and fallback behavior differs from kernel QPs. The source contains a `//FIXME` near an allocation error label, highlighting fragile unwinding around `create_qp()`.

## Test/Build Signals
Compilation must validate all firmware struct offsets and `BUILD_BUG_ON()` assumptions. Functional signals include RC QP create/destroy with and without SRQ, user mmap setup, send/write/read/local-invalidate/fast-register posting, DB flow-control modes, QP transitions during connect/disconnect/error, CQ flush completion generation, and SRQ limit events. Stress tests should exercise queue wrap, on-chip SQ allocation, failed allocation unwinds, and concurrent destroy while completions or endpoint transitions are active.
