# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_req.c

## Purpose
`rxe_req.c` implements the requester side of RXE QPs and the send task driver that pairs requester and completer progress. It packetizes send-queue WQEs, handles retries and RNR waits, performs local operations, throttles inflight SKBs, and transmits packets.

## Important APIs/Data Structures
- `rxe_requester()` is the main requester state/progress function.
- `rxe_sender()` runs both requester and completer work for a QP.
- `rnr_nak_timer()` schedules requester retry after RNR NAK delay.
- Helpers such as `req_retry()`, `next_opcode()`, `finish_packet()`, `update_wqe_state()`, `update_wqe_psn()`, and `update_state()` drive packet sequencing.
- WQE state comes from `enum wqe_state` in `rxe_verbs.h`.

## Control Flow
The requester checks QP validity and state, flushes WQEs in error state, resets request tracking in RESET, and processes retry requests when timers fire. It obtains the next send WQE, enforces fencing, executes local operations immediately, enforces RC PSN and inflight SKB windows, computes the next packet opcode, checks RDMA read/atomic resources, chooses payload size by MTU, builds an SKB, fills headers and payload, transmits through `rxe_xmit_packet()`, then updates WQE and QP request state. Errors mark the WQE failed and move the QP to ERR.

## Dependencies
This file depends on RXE queue helpers, opcode metadata, address-vector lookup, packet/header builders, MR/MW local operation helpers, network transmit, timers, and the completer entry point.

## Integration Points
`rxe_qp.c` initializes `send_task` with `rxe_sender()`. `rxe_verbs.c` posts WQEs into the SQ and schedules the task. `rxe_resp.c` and completer logic feed ACK, RNR, retry, and completion state back into requester fields.

## Risks
Requester correctness depends on PSN arithmetic, opcode sequencing across multi-packet messages, retry reconstruction of partially completed WQEs, and strict resource throttling. Fencing and local invalidation ordering are easy to break. Error paths must free SKBs and release AH refs.

## Test/Build Signals
Runtime tests should cover all supported WR opcodes, inline and SGE payloads, multi-packet MTU splits, RC retry after lost ACK, RNR retry, read/atomic depth exhaustion, UD oversize behavior, local invalidate/register/bind operations, and QP error flushing.
