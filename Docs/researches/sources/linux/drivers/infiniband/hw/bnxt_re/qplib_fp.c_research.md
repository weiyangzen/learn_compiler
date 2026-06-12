# Research: sources/linux/drivers/infiniband/hw/bnxt_re/qplib_fp.c

## Purpose

`qplib_fp.c` implements the bnxt_re qplib fast path: notification queues, shared receive queues, queue pairs, send/receive posting, completion queues, CQ polling, CQ resize/destroy, QP flush handling, and error completion synthesis. It is the hardware-facing execution layer used by verbs code after resources and firmware command transport have been initialized.

The file turns qplib software work requests into hardware WQEs, rings doorbells, consumes NQ/CQ entries, maps firmware event formats into qplib CQEs, and coordinates QP error cleanup across SQ/RQ flush lists.

## Important APIs/Data Structures

Public qplib APIs implemented here include:

- NQ lifecycle: `bnxt_qplib_alloc_nq()`, `bnxt_qplib_enable_nq()`, `bnxt_qplib_nq_start_irq()`, `bnxt_qplib_nq_stop_irq()`, `bnxt_qplib_disable_nq()`, `bnxt_qplib_free_nq()`, and `bnxt_re_synchronize_nq()`.
- SRQ lifecycle and posting: `bnxt_qplib_create_srq()`, `bnxt_qplib_query_srq()`, `bnxt_qplib_destroy_srq()`, and `bnxt_qplib_post_srq_recv()`.
- QP lifecycle and state: `bnxt_qplib_create_qp1()`, `bnxt_qplib_create_qp()`, `bnxt_qplib_modify_qp()`, `bnxt_qplib_query_qp()`, `bnxt_qplib_destroy_qp()`, `bnxt_qplib_clean_qp()`, `bnxt_qplib_free_qp_res()`, and `bnxt_qplib_mark_qp_error()`.
- Posting and helpers: `bnxt_qplib_post_send()`, `bnxt_qplib_post_send_db()`, `bnxt_qplib_post_recv()`, `bnxt_qplib_post_recv_db()`, `bnxt_qplib_get_qp1_sq_buf()`, `bnxt_qplib_get_qp1_rq_buf()`, `bnxt_qplib_get_rq_prod_index()`, and `bnxt_qplib_get_qp_buf_from_index()`.
- CQ lifecycle and polling: `bnxt_qplib_create_cq()`, `bnxt_qplib_resize_cq()`, `bnxt_qplib_resize_cq_complete()`, `bnxt_qplib_destroy_cq()`, `bnxt_qplib_poll_cq()`, `bnxt_qplib_is_cq_empty()`, `bnxt_qplib_req_notify_cq()`, `bnxt_qplib_process_flush_list()`, and `bnxt_qplib_flush_cqn_wq()`.

Important data structures are declared in `qplib_fp.h`: `bnxt_qplib_qp`, `bnxt_qplib_q`, `bnxt_qplib_swq`, `bnxt_qplib_swqe`, `bnxt_qplib_cq`, `bnxt_qplib_cqe`, `bnxt_qplib_srq`, and `bnxt_qplib_nq`.

## Control Flow

NQ setup allocates a hardware queue with `bnxt_qplib_alloc_init_hwq()`, maps the consumer doorbell, creates a workqueue for deferred CQ notifications, requests an MSI-X IRQ, sets affinity hints, and arms the NQ. The IRQ handler only prefetches and schedules a tasklet. `bnxt_qplib_service_nq()` consumes valid NQEs under the hardware queue lock, handles CQ notifications and SRQ events, updates toggle bits/user pages, calls the registered handlers, advances the consumer index, and rings the NQ doorbell.

SRQ creation allocates a hardware queue, sends `CREATE_SRQ` over RCFW, allocates a software receive index list for kernel SRQs, initializes doorbell metadata, and arms the SRQ. Posting an SRQ receive removes an index from the free list, fills `rq_wqe` SGEs, stores the WR ID in the software queue, advances hardware producer state, and rings the SRQ producer doorbell.

QP creation programs `CREATE_QP1` or `CREATE_QP`, sets SQ/RQ PBL addresses and sizes, wires CQs, SRQ, DPI, PD, QP flags, optional ORRQ/IRRQ, and header buffers for QP1. On success it allocates software queues for kernel QPs, initializes doorbell metadata, initializes PSN table pointers, sets state to RESET, and stores the QP handle in the RCFW QP table for async events.

QP modification filters requested attributes based on current and new state, adds mandatory attributes for optimized transitions, builds a `MODIFY_QP` command, sends it through RCFW, updates rate-limit status when present, and records the new current state. QP query allocates a side buffer, sends `QUERY_QP`, and copies hardware state back into the qplib QP object.

Send posting validates QP state, computes required slots for static or variable WQE mode, checks queue fullness including queue-full delta, reserves a software queue entry, fills base and extension headers, copies inline data or SGEs, handles operation-specific fields, advances PSNs, writes PSN/MSN search state, advances software and hardware producer state, and optionally schedules CQ handling for error-state posts. Receive posting performs analogous RQ work with RQ WQE headers and SGEs.

CQ polling loops while valid CQEs and caller budget remain. It dispatches by CQE type to request, RC response, UD response, raw/QP1 response, terminal, or cutoff processors. Those processors translate hardware CQEs into qplib CQEs, advance SQ/RQ/SRQ software consumers, mark QPs error on failures, add QPs to flush lists, and handle CQ resize cutoff completion. After polling hardware entries it rings the CQ consumer doorbell.

Flush handling tracks QPs on SQ and RQ flush lists protected by each CQ's `flush_lock`. `bnxt_qplib_process_flush_list()` fabricates flushed-error CQEs for outstanding SQ/RQ software entries until the caller budget is exhausted.

## Dependencies

This file depends on Linux interrupt, spinlock, PCI, delay, prefetch, Ethernet, bnxt ULP, and RDMA MAD/address headers. Internal dependencies include `roce_hsi.h` for hardware command/CQE/WQE formats, `qplib_res.h` for hardware queue allocation and doorbells, `qplib_rcfw.h` for firmware commands and QP table mapping, `qplib_sp.h` for slow-path helpers, `qplib_fp.h` for fast-path types, `bnxt_re.h`, and `ib_verbs.h`.

All create/modify/query/destroy operations use `bnxt_qplib_rcfw_send_message()`. All queue memory is allocated/freed with `bnxt_qplib_alloc_init_hwq()` and `bnxt_qplib_free_hwq()`. Doorbell updates use qplib doorbell helpers from the resource layer.

## Integration Points

The upper verbs layer supplies qplib QP/CQ/SRQ objects and calls these APIs from create/modify/query/post/poll/destroy verbs paths. The main driver registers `bnxt_re_cqn_handler()` and `bnxt_re_srqn_handler()` as NQ handlers, so NQ events fan back into IB completion and SRQ event callbacks.

RCFW async QP errors call `bnxt_qplib_mark_qp_error()` and use the RCFW QP table populated in QP creation. CQ destroy synchronizes with NQ delivery by waiting for reported CNQ event counts and cleaning matching NQEs.

User-space integration appears through user-backed SG info and user-visible CQ/SRQ toggle pages updated in NQ processing. Kernel-only QPs and SRQs get software queues allocated here.

## Risks

The highest risk area is concurrency between posting, polling, async QP errors, flush list manipulation, NQ tasklets, and teardown. The file uses CQ `compl_lock`, CQ `flush_lock`, hardware queue locks, and workqueue flushing; changing lock order can deadlock or miss flushed completions.

Queue index arithmetic is delicate. Static and variable WQE modes use different slot counts, producer increments, and error CQE mapping. Incorrect `max_sw_wqe`, `slot_idx`, `slots`, or PSN/MSN table handling can corrupt completions or retransmission tracking.

QP handle values are embedded in hardware CQEs/NQEs and later cast back to pointers. Destroy paths must remove handles from the RCFW table and clean CQ entries to avoid stale pointer dereferences.

Error paths must preserve resource ownership. For example, `destroy_qp()` temporarily removes the table entry and restores it if firmware destroy fails; CQ resize allocates `resize_hwq` and only swaps it on completion; SRQ destroy frees `swq` even if firmware destroy returns an error.

The WA9060 phantom completion logic is generation-specific and stateful. It changes SQ condition, phantom, and single flags based on PSN search marks and CQ lookahead; regressions can stall completions or fabricate them incorrectly.

## Test/Build Signals

Build signals include successful compilation of all hardware struct casts and command/CQE fields against `roce_hsi.h`, lock annotation compatibility, and exported prototype matches with `qplib_fp.h`.

Runtime signals should cover NQ IRQ request/arm, CQ notification delivery, SRQ threshold events, QP create/modify/query/destroy, send/receive post with doorbell ringing, CQ polling for request and response completions, CQ resize cutoff completion, and clean CQ/QP/SRQ teardown.

Stress tests should exercise shared and separate send/receive CQs, SRQ and non-SRQ QPs, QP1/raw paths, variable WQE mode, inline sends, RDMA read/write, atomics, fast-register MR, bind MW, CQ overrun/error CQEs, terminal CQEs, async QP fatal events, and polling while QPs are being destroyed.
