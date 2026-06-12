# Research: sources/linux/drivers/infiniband/hw/hfi1/rc.c

## Purpose

This file implements the HFI1 Reliable Connected transport path. It builds outgoing RC request packets, builds and sends responder ACK/NAK/RDMA-read response packets, consumes incoming ACKs and read responses, handles requester retry/PSN rewind, processes inbound RC SEND/RDMA/atomic requests, and integrates congestion feedback and TID RDMA extensions into the RC state machine.

## Important APIs/Data Structures

- `hfi1_make_rc_req()` is the requester send-builder entry used by the shared send engine. It constructs BTH/RETH/AETH/atomic/TID headers and fills `struct verbs_txreq` state for SDMA/PIO transmission.
- `make_rc_ack()` is the responder-side packet builder for ACKs, atomics, RDMA read responses, and TID RDMA responses queued in `qp->s_ack_queue`.
- `hfi1_send_rc_ack()` builds a small inline ACK/NAK packet for immediate PIO send, falling back to queued send-engine ACKs when responder work is pending or PIO buffers are unavailable.
- `do_rc_ack()` consumes incoming ACK/NAK AETH state, completes SWQEs, updates retry/RNR/credit state, and schedules restarts.
- `hfi1_rc_rcv()` is the main inbound RC packet dispatcher for both request and response opcodes.
- `find_prev_entry()`, `update_ack_queue()`, `release_rdma_sge_mr()`, and `restart_sge()` are shared ack-queue/retry helpers declared or inlined through `rc.h`.
- Key state is held in `struct rvt_qp`: send queue indices (`s_cur`, `s_tail`, `s_acked`, `s_last`), receive PSNs (`r_psn`, `r_ack_psn`), ACK queue indices (`r_head_ack_queue`, `s_tail_ack_queue`, `s_acked_ack_queue`), retry counters, locks, and state flags.
- HFI1-private RC/TID state lives under `struct hfi1_qp_priv`, including SDMA engine selection, TID RDMA counters, AHG state, timeout shifts, and receive context pointers.

## Control Flow

- Outbound send flow starts in `hfi1_make_rc_req()` with `qp->s_lock` held. It allocates a tx request, gives responder work priority via `make_rc_ack()`, checks QP send state and wait flags, then builds a request based on the current WQE opcode.
- SEND and RDMA WRITE WQEs are segmented by PMTU into FIRST/MIDDLE/LAST packets. Immediate and invalidate variants add the appropriate extended transport header fields. Middle packets may use SDMA AHG when available.
- RDMA READ and atomics consume `s_num_rd_atomic` capacity and request ACKs. Local invalidate/register operations are completed without packet construction once previous sends drain.
- TID RDMA READ/WRITE WQEs use additional builders such as `hfi1_build_tid_rdma_write_req()` and `hfi1_build_tid_rdma_read_req()`, maintain per-request segment state, and feed the same RC retry timers and PSN tracking.
- `hfi1_rc_send_complete()` runs after transmit completion. It decrements responder ACK counts, advances `s_sending_psn`, starts retry timers when ACK-request bits were sent, completes SWQEs whose DMA has retired, and wakes senders blocked on `RVT_S_WAIT_PSN`.
- Incoming responses enter `rc_rcv_resp()`. ACK/ATOMIC_ACK paths call `do_rc_ack()`, while RDMA read response FIRST/MIDDLE/LAST/ONLY packets validate sequence and length, copy payload into the requester SGE, and then complete through ACK processing.
- Incoming requests enter `hfi1_rc_rcv()` after `hfi1_ruc_check_hdr()`, ECN processing, and optional OPFN handling. The function validates PSN and opcode sequence, handles duplicate/error packets through `rc_rcv_error()`, then processes SEND, RDMA WRITE, RDMA READ, atomic, and immediate/invalidate variants.
- RDMA READ and atomic requests enqueue `struct rvt_ack_entry` items and schedule the send engine for responses. Regular request ACKs may be sent inline, deferred on `rcd->qp_wait_list`, or queued through the send engine.
- Retry flow uses `hfi1_restart_rc()` and `reset_psn()` to rewind requester state to a target PSN, update outstanding RDMA atomic counts, select a restart state, and force ACK-request mode when needed.

## Dependencies

- RDMA core and rdmavt types from `<rdma/rdma_vt.h>` and `<rdma/rdmavt_qp.h>` provide QP, WQE, MR, CQ, and state-machine contracts.
- Local headers `hfi.h`, `qp.h`, `rc.h`, `verbs_txreq.h`, and `trace.h` provide HFI1 packet formats, private QP state, tx request allocation, tracing, and helper declarations.
- Shared RUC helpers from `ruc.c` are used for header construction and send scheduling.
- SDMA integration comes through tx request fields, AHG flags, `sdma_engine_progress_schedule()`, and per-QP SDMA engine selection.
- TID RDMA integration depends on builders, timers, and request structures implemented outside this file but called heavily from the RC paths.
- Hardware/link helpers provide PIO buffer allocation, PBC construction, ECN/BECN processing, port state checks, congestion logging, P_Key validation, and LID/SL/SC mapping.

## Integration Points

- `hfi1_do_send()` in `ruc.c` selects `hfi1_make_rc_req()` for RC QPs and repeatedly calls it until no more packets can be built.
- Receive dispatch from the broader QP receive path calls `hfi1_rc_rcv()` with `qp->r_lock` held; header-error handling can call `hfi1_rc_hdrerr()`.
- Completion paths report work completions through rdmavt helpers such as `rvt_qp_complete_swqe()`, `rvt_recv_cq()`, `rvt_send_complete()`, and `hfi1_trdma_send_complete()`.
- ACK/NAK retry behavior is coupled to rdmavt timers: `rvt_add_retry_timer()`, `rvt_mod_retry_timer()`, `rvt_stop_rc_timers()`, and `rvt_add_rnr_timer()`.
- Congestion control is tied in through `process_becn()`, FECN/BECN bits in ACK construction, per-port CCA timers, and congestion log state.
- OPFN uses special atomic request handling and reply helpers so feature negotiation shares the RC atomic path without becoming a normal user atomic.

## Risks

- The file is highly stateful and lock-sensitive. Many operations require `qp->s_lock`, `qp->r_lock`, or both, and retry code intentionally changes requester send state from ACK-processing context.
- PSN arithmetic is central to correctness. Off-by-one errors around `s_last_psn`, `s_psn`, `s_sending_psn`, ACK-request bits, and TID segment PSNs can cause duplicate completion, missed retry, or data corruption.
- ACK queue wraparound must preserve entries until duplicate RDMA read/atomic requests can be answered. Incorrect `s_tail_ack_queue` or `s_acked_ack_queue` updates risk lost responses or reused entries.
- TID RDMA paths add independent segment counters and timers on top of the base RC model, increasing the chance of inconsistent state after retries, RNR, or class B NAKs.
- Inline ACK sending and send-engine ACK queuing must remain ordered with responder work; sending an ACK while RDMA read or atomic responses are pending can violate RC semantics.
- Several error paths deliberately defer NAKs to avoid amplifying congestion. Changing this timing can affect link behavior under packet loss or receive queue exhaustion.

## Test/Build Signals

- Build signal: this file must compile with the HFI1, rdmavt, TID RDMA, and tracing declarations in scope; unresolved TID builder/timer symbols or mismatched opcode constants would surface at compile/link time.
- Runtime signal: RC ping-pong, SEND with immediate/invalidate, RDMA WRITE, RDMA READ, atomic compare/swap, and fetch/add each exercise distinct opcode paths.
- Retry signal: sequence NAK, RNR NAK, retry-exceeded, and link-abort tests should show correct timer behavior and work completion statuses.
- TID signal: TID RDMA READ/WRITE tests should cover segmented requests, retries, RNR, WRITE RESP loss, and delayed completions.
- Observability signal: tracepoints such as `trace_hfi1_sender_make_rc_req`, `trace_hfi1_ack`, `trace_hfi1_sender_restart_rc`, and per-port counters (`rc_acks`, `n_rc_resends`, `n_seq_naks`, `n_rnr_naks`) indicate path coverage.
