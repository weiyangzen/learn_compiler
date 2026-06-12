# Research: sources/linux/drivers/infiniband/hw/erdma/erdma_cq.c

## Purpose
This file implements ERDMA completion queue polling, CQ notification arming, CQE-to-work-completion translation, and CQE cleanup for destroyed or reset QPs.

## Important APIs/Data Structures
- `erdma_req_notify_cq()` arms a CQ and optionally reports missed events.
- `erdma_poll_cq()` polls CQEs into RDMA core `struct ib_wc` entries.
- `erdma_remove_cqes_of_qp()` removes pending CQEs for a specific QPN from a kernel CQ.
- `wc_mapping_table` maps ERDMA opcodes to RDMA core work-completion opcodes.
- `map_cqe_status` maps ERDMA completion syndromes to `ib_wc_status` and vendor error codes.

## Control Flow
Polling checks the owner bit at the current CQ consumer index. For each valid CQE, it advances CI, executes a DMA read barrier, extracts QPN, WQE index, qtype, syndrome, and opcode, finds the QP by QPN, resolves the work request ID from the send or receive WR table, updates send queue CI for SQ completions, fills byte length, opcode, immediate/invalidate data, UD source metadata when applicable, status, vendor error, and QP pointer, then returns the completion to RDMA core.

Notification writes a CQ doorbell record and MMIO doorbell containing CQN, CI, command sequence, notify count, arm bit, and solicited bit. CQE removal scans valid CQEs, compacts entries not belonging to the target QPN, preserves owner-bit semantics, and updates CQ CI.

## Dependencies
- Depends on `erdma_verbs.h` for ERDMA object wrappers and QP/CQ lookup helpers.
- Depends on `erdma_hw.h` CQE layout, opcodes, status values, and doorbell masks.
- Uses RDMA core work-completion types and CQ notification flags.
- Uses spinlocks and DMA read barriers for kernel CQ synchronization.

## Integration Points
- Registered as `poll_cq` and `req_notify_cq` in ERDMA device ops.
- CEQ handlers in `erdma_eq.c` invoke CQ completion callbacks that usually lead consumers to poll this CQ.
- QP reset/error paths in `erdma_qp.c` call `erdma_remove_cqes_of_qp()`.

## Risks
- If `find_qp_by_qpn()` fails, polling skips the CQE; repeated invalid CQEs can reduce useful completion visibility.
- Opcode values index `wc_mapping_table` without an explicit bounds clamp, so hardware must provide valid opcode values.
- CQ compaction must preserve owner bits correctly across ring wrap or it can hide or duplicate completions.
- UD metadata processing is conditional on RoCEv2 and QP type; incorrect protocol detection would fill wrong WC fields.

## Test/Build Signals
- Runtime signals include successful CQ arming, completion callbacks, polling send/recv/RDMA/atomic completions, immediate/invalidate propagation, and CQ error handling.
- Negative-path tests should cover QP teardown with outstanding CQEs and CQ notification missed-event reporting.
