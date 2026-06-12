# Research: sources/linux/drivers/infiniband/hw/cxgb4/cq.c

## Purpose

`cq.c` implements completion queue creation, destruction, arming, polling, and flush handling for iw_cxgb4. It allocates firmware CQ resources, maps CQ memory to user contexts when needed, converts Chelsio `t4_cqe` entries into RDMA `ib_wc` completions, and fabricates software CQEs during QP/SRQ flush.

## Important APIs/Data Structures

- `struct c4iw_cq` wraps `struct ib_cq`, a `struct t4_cq`, driver/device back-pointers, locking, completion-handler locking, a refcount, a release completion, a destroy skb, and a WR wait object.
- `create_cq()` and `destroy_cq()` issue `FW_RI_RES_WR` resource work requests for CQ create/reset.
- `c4iw_create_cq()` and `c4iw_destroy_cq()` are the RDMA-core visible create/destroy operations.
- `c4iw_poll_cq()` and `c4iw_poll_cq_one()` expose CQ polling and call the internal `poll_cq()` translator.
- Flush helpers include `c4iw_flush_rq()`, `c4iw_flush_sq()`, `c4iw_flush_hw_cq()`, `c4iw_count_rcqes()`, and `c4iw_flush_srqidx()`.
- CQE helpers insert synthetic receive/send CQEs, synthesize read-request completions from read-response hardware CQEs, and maintain software CQ producer/consumer indices.

## Control Flow

`c4iw_create_cq()` validates flags, entry count, and completion vector, detects legacy 32-byte CQE user ABI from `udata->inlen`, allocates a WR wait object and destroy skb, rounds entries for hardware requirements, accounts for status page/full-empty separation, sets minimum and maximum hardware queue sizing, and calls `create_cq()`. After firmware creation, it initializes locks/refcount, inserts the CQ in `rhp->cqs`, and, for user CQs, returns CQ metadata and installs mmap entries for the CQ memory and GTS/BAR2 page.

`create_cq()` obtains a CQID, allocates kernel software queue memory for kernel CQs, allocates coherent hardware CQ memory, sets the status-page error pointer, builds a `FW_RI_RES_WR` CQ write request, waits for firmware completion, initializes CQ generation/GTS/device fields, and resolves BAR2 addresses.

Polling starts at `c4iw_poll_cq()`, which holds the CQ lock and repeatedly calls `c4iw_poll_cq_one()` until entries are filled or an error/empty status occurs. `c4iw_poll_cq_one()` peeks at the next CQE, resolves the QP by QPID, locks QP and SRQ if present, and delegates to `__c4iw_poll_cq_one()`.

`poll_cq()` performs the low-level CQE state machine: it skips CQEs with no QP, skips hardware CQEs for flushed WQs, ignores TERMINATE and special peer-to-peer/read-response CQEs, converts read responses into send-side read completions, marks WQs in error on CQE status, validates receive MSN ordering, handles out-of-order send completions through the software SQ, reaps SQ/RQ/SRQ WRs, flushes now in-order completions into the software CQ, and consumes either hardware or software CQ entries.

`__c4iw_poll_cq_one()` maps CQE opcode/type/status to `ib_wc` fields. Receive CQEs become `IB_WC_RECV` or `IB_WC_RECV_RDMA_WITH_IMM`; send CQEs become RDMA write/read/send/local-inv/reg-mr completions. It maps T4 error statuses to RDMA work-completion statuses and invalidates MRs for failed fast-register or receive-with-invalidate paths.

Destruction removes the CQ from `rhp->cqs`, drops the reference, waits for release, sends the firmware reset through `destroy_cq()`, frees memory, returns the CQID, and releases the WR wait object.

## Dependencies

This file depends on `iw_cxgb4.h` for driver structures, resource helpers, xarray lookup helpers, WR wait helpers, and prototypes. It depends on `t4.h`-style CQ/WQ helpers and macros for CQE parsing, CQ producer/consumer movement, WQ state, and software CQ insertion. It uses RDMA uverbs data-copy and mmap integration for user CQ creation.

## Integration Points

- `device.c` and event handling use `dev->cqs` xarray entries created here.
- `ev.c` uses `c4iw_cq_rem_ref()` and completion-handler paths when async events reference CQs.
- QP/SRQ code depends on the flush helpers to synthesize completions during error, destroy, and SRQ-specific flush cases.
- `mem.c` integration appears through `c4iw_invalidate_mr()` when receive invalidation or failed fast registration changes MR state.
- User-space ABI integration occurs through `struct c4iw_create_cq_resp`, mmap keys, CQ memory DMA address, BAR2/GTS mapping, and the 32-byte versus 64-byte CQE compatibility flag.

## Risks

- CQ polling is sensitive to lock ordering: CQ lock is outermost in poll/flush paths, then QP lock, then SRQ lock when present.
- Read-response conversion assumes `oldest_read` is valid in relevant paths; regressions in SQ bookkeeping can break RDMA read completions.
- Software CQ insertion must avoid producer/consumer corruption and preserve in-order completions after out-of-order hardware completions.
- User CQ setup must keep CQE size, status-page offset, mmap length, and BAR2 mapping consistent with user ABI.
- Destroy waits on refcount release; leaked refs from event/QP paths can hang CQ destruction.
- Error-code translation determines application-visible RDMA status and can hide hardware faults if mapped too broadly.

## Test/Build Signals

- Build should catch ABI structure, `ib_wc`, and firmware resource WR field mismatches.
- Runtime signals include successful kernel and user CQ creation/destruction, mmap of CQ and GTS pages, CQ arming with missed-event reporting, and polling both 32-byte and 64-byte CQE user modes.
- Completion tests should cover receive send/send-with-invalidate/write-immediate, send RDMA write/read/send/local-inv/fast-register, unsignaled WR reaping, out-of-order read completions, SRQ receive completions, and CQ flush after QP error.
- Error-path tests should include CQID exhaustion, DMA allocation failure, BAR2 mapping failure for user CQs, firmware create/reset failure, and CQ destroy while async events are active.
