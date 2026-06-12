# Research: sources/linux/drivers/infiniband/hw/hfi1/rc.h

## Purpose

This header provides small shared helpers and declarations for the HFI1 RC transport implementation. It exposes ACK-queue management, deferred response scheduling, PSN-based SGE restart logic, RDMA read SGE reference cleanup, and the main ACK/completion helper prototypes used across RC-related files.

## Important APIs/Data Structures

- `OP(x)` shortens `IB_OPCODE_RC_*` constants for RC opcode construction and comparisons.
- `update_ack_queue()` advances `qp->s_tail_ack_queue` and `qp->s_acked_ack_queue` after an ACK queue entry can be reused, wrapping at `rvt_size_atomic()`.
- `rc_defered_ack()` marks a QP for deferred response/NAK handling by setting `RVT_R_RSP_NAK`, taking a QP reference, and adding `qp->rspwait` to `rcd->qp_wait_list`.
- `restart_sge()` computes a byte offset from `delta_psn(psn, wqe->psn) * pmtu` and calls `rvt_restart_sge()` to rebuild an SGE state for retransmission or RDMA read response copying.
- `release_rdma_sge_mr()` drops a memory-region reference stored in `struct rvt_ack_entry` and clears the pointer.
- Declared cross-file APIs are `find_prev_entry()`, `do_rc_ack()`, and `do_rc_completion()`.
- The key structures referenced are `struct rvt_qp`, `struct rvt_ack_entry`, `struct rvt_sge_state`, `struct rvt_swqe`, `struct hfi1_ctxtdata`, and `struct hfi1_ibport`.

## Control Flow

- ACK queue consumers call `update_ack_queue()` when the oldest queued responder entry is safe to retire. The helper synchronizes the tail and acked-tail positions and returns the response state to `ACKNOWLEDGE`.
- Receive-side error handling calls `rc_defered_ack()` when it wants a NAK or response sent after the receive queue drains. The helper avoids duplicate list insertion by checking `list_empty(&qp->rspwait)`.
- Retry and response-copy paths call `restart_sge()` when a PSN points into the middle of a WQE. The helper converts PSN distance to a byte offset using PMTU.
- RDMA read response builders and duplicate request handlers call `release_rdma_sge_mr()` before replacing or retiring `rvt_ack_entry.rdma_sge`.
- `rc.c` provides the declared functions so other HFI1 RC/TID code can find prior ACK entries, process ACKs, and complete SWQEs under the same locking contract.

## Dependencies

- The header depends on rdmavt QP, SGE, WQE, and ACK entry definitions being included before use through local HFI1 headers.
- It relies on InfiniBand RC opcode constants and queue sizing from `ib_to_rvt()` and `rvt_size_atomic()`.
- List manipulation and QP reference helpers come from the kernel list API and rdmavt (`rvt_get_qp()`, `rvt_put_qp()` in callers).
- Memory region lifetime is delegated to `rvt_put_mr()`.

## Integration Points

- `rc.c` includes this header for inline helpers and exports the declared RC routines.
- Receive paths use `rc_defered_ack()` to coordinate with receive context wait lists processed outside this header.
- Retry paths in `rc.c` use `restart_sge()` to rebuild send and RDMA read state after PSN rewinds.
- ACK queue state is shared between inbound request handling, duplicate request handling, and responder packet construction.

## Risks

- `update_ack_queue()` assumes the ACK queue size is `rvt_size_atomic() + 1` and uses `>` for wraparound. A size contract change would require auditing all ACK queue users.
- `rc_defered_ack()` takes a QP reference only when adding to the list. Any caller that manually removes `rspwait` must balance that reference.
- `restart_sge()` assumes fixed PMTU-sized packet advancement for the relevant WQE. It is inappropriate for protocols whose PSN spacing does not map directly to PMTU chunks.
- `release_rdma_sge_mr()` is intentionally small but important; forgetting to call it before overwriting `rdma_sge` can leak MR references.
- The spelling `rc_defered_ack` is part of the local API despite the typo; renaming would require all selected users to change together.

## Test/Build Signals

- Build signal: users must include enough type definitions before this header; incomplete `struct rvt_qp` or missing `IB_OPCODE_RC_*` macros will fail compilation.
- Runtime signal: duplicate RDMA read/atomic requests and ACK queue wraparound exercise `update_ack_queue()` and `find_prev_entry()` interactions.
- Retry signal: RDMA READ response restart and SEND/RDMA WRITE retransmission paths exercise `restart_sge()`.
- Lifetime signal: memory-region reference debugging or leak detection around RDMA read responder entries can validate `release_rdma_sge_mr()` use.
