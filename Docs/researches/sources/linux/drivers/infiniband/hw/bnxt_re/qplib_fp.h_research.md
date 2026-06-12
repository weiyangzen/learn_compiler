# Research: sources/linux/drivers/infiniband/hw/bnxt_re/qplib_fp.h

## Purpose

`qplib_fp.h` declares the bnxt_re qplib fast-path interface and the core in-memory structures used for SRQs, QPs, SQ/RQ software queues, CQs, CQEs, NQs, and work requests. It is the contract between the upper verbs code, the qplib fast-path implementation in `qplib_fp.c`, the resource layer, and firmware command formats from `roce_hsi.h`.

The header also contains small inline helpers for queue fullness, WQE sizing, queue depth calculation, MSN table entry construction, inline length calculation, and QP WQE mode checks.

## Important APIs/Data Structures

Important work request structures:

- `bnxt_qplib_sge`: address, lkey, and byte size for one scatter-gather element.
- `bnxt_qplib_swqe`: software WQE used by callers to describe sends, receives, RDMA, atomics, local invalidate, fast-register MR, and bind MW operations.
- Temporary extension headers such as `sq_ud_ext_hdr`, `sq_raw_ext_hdr`, `sq_rdma_ext_hdr`, `sq_atomic_ext_hdr`, `sq_fr_pmr_ext_hdr`, `sq_bind_ext_hdr`, and `rq_ext_hdr`, used by the C implementation when assembling hardware WQEs.

Important queue and resource structures:

- `bnxt_qplib_swq`: per-post software metadata, including WR ID, next index, WQE type, flags, PSN tracking, slot index, slot count, and PSN/MSN search pointers.
- `bnxt_qplib_q`: one SQ or RQ, combining hardware queue, software queue, doorbell info, SG info, queue limits, PSN state, flush state, and phantom completion state.
- `bnxt_qplib_qp`: complete QP state, including PD/DPI, type, firmware ID, state and modify masks, path attributes, SQ/RQ/SRQ/CQ pointers, ORRQ/IRRQ, QP1 header buffers, flush list nodes, PSN/MSN metadata, and rate-limit state.
- `bnxt_qplib_srq`: SRQ object with PD/DPI, doorbell, firmware ID, queue sizes, CQ, hardware queue, software queue free list, SG info, event ring, lock, and toggle state.
- `bnxt_qplib_cq`: CQ object with DPI/doorbell, firmware ID, hardware and resize queues, associated NQ, waitqueue, flush lists, arm state, completion and flush locks, CNQ event count, and coalescing parameters.
- `bnxt_qplib_cqe`: qplib completion format emitted by `bnxt_qplib_poll_cq()`.
- `bnxt_qplib_nq`: notification queue object with PCI device, hardware queue, doorbell mapping, ring ID, MSI-X vector, tasklet, workqueue, budget, load, and registered CQ/SRQ handlers.

The header prototypes all public fast-path APIs implemented by `qplib_fp.c`, covering NQ, SRQ, QP, posting, CQ, flush, and synchronization operations.

## Control Flow

The header itself does not execute large control flows, but its inline helpers encode important fast-path assumptions. `bnxt_qplib_queue_full()` compares producer and consumer indices in a ring and treats limited availability as full. `bnxt_qplib_get_swqe()` returns the next software queue entry at `swq_start`, while `bnxt_qplib_swq_mod_start()` advances `swq_start` through the software queue linked list.

WQE sizing helpers distinguish static and variable WQE modes. `bnxt_qplib_get_depth()` computes the number of 16-byte slots for a queue from WQE size and WQE count, aligning variable SQ depths to the hardware slot alignment. `bnxt_qplib_set_sq_size()`, `bnxt_qplib_set_sq_max_slot()`, and `bnxt_qplib_set_rq_max_slot()` feed create and doorbell setup.

Completion validity helpers `CQE_CMP_VALID()` and `NQE_CMP_VALID()` compare hardware valid/toggle bits against software epoch flags. These macros gate all further reads from CQ/NQ entries in the implementation and are paired with DMA read barriers there.

## Dependencies

The header includes `<rdma/bnxt_re-abi.h>` and relies on hardware structures and constants that are included before or alongside it, especially `roce_hsi.h` and qplib resource definitions. It refers to `bnxt_qplib_res`, `bnxt_qplib_pd`, `bnxt_qplib_dpi`, `bnxt_qplib_db_info`, `bnxt_qplib_hwq`, `bnxt_qplib_sg_info`, `bnxt_qplib_chip_ctx`, `bnxt_qplib_ah`, and hardware CQ/WQE structs.

The header's API depends on Linux kernel synchronization and memory types such as `spinlock_t`, `wait_queue_head_t`, `atomic_t`, `tasklet_struct`, `workqueue_struct`, `work_struct`, `cpumask_t`, `dma_addr_t`, and `list_head`.

## Integration Points

`qplib_fp.c` implements this API. Upper bnxt_re verbs code consumes this header to create CQs/QPs/SRQs, post WRs, poll completions, and request notifications. `main.c` consumes the NQ functions to allocate, enable, stop, restart, and free notification queues around device lifecycle and MSI-X recovery.

`qplib_rcfw.c` depends on `bnxt_qplib_mark_qp_error()` for async QP error processing. `qplib_res.c` provides the `bnxt_qplib_hwq` allocator and BAR/doorbell backing used by the structures in this header.

User ABI integration is visible through fields that support user queues and user toggle pages, while the hardware interface is visible through firmware IDs, PBLs, CQ/NQ valid macros, and hardware WQE/CQE extension structs.

## Risks

This header is a shared contract. Changing field layout or semantics can break verbs code, fast-path implementation, and firmware command setup simultaneously. Fields like `swq_start`, `swq_last`, `slots`, `flushed`, `toggle`, `dbinfo.flags`, and `cur_qp_state` are relied on by multiple paths and are easy to corrupt with partial updates.

Several constants encode hardware limits, including inline payload size, QP1 header sizes, CQ/NQ element sizes, NQE depth, IRRQ/ORRQ conversions, and WQE slot alignment. Incorrect updates can cause firmware command rejection or hardware queue memory corruption.

The software queue model uses linked indices rather than simple monotonic counters. Any caller that updates `next_idx`, `swq_start`, or `swq_last` without following the implementation's locking and ordering can break completion matching.

The valid-bit macros must remain consistent with hardware toggle semantics and software epoch flags. A mismatch can make the pollers either skip valid entries or consume stale entries.

## Test/Build Signals

Build signals include successful inclusion from `qplib_fp.c`, `main.c`, `qplib_rcfw.c`, and upper verbs files, with all struct members and prototypes matching their implementations.

Runtime validation should focus on paths that exercise the declarations: creating/destroying NQs, SRQs, CQs, QP1, RC/UD/GSI QPs, posting all supported `bnxt_qplib_swqe` operation types, polling all CQE families, and using CQ notification and flush-list APIs.

Static analysis should pay attention to ring arithmetic, lock pairing around CQ flush locks, hardware queue depth calculations, and conversions between RDMA limits and IRRQ/ORRQ slot counts.
