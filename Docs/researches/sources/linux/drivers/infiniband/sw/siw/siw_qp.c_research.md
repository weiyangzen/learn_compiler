# Research: sources/linux/drivers/infiniband/sw/siw/siw_qp.c

## Purpose
`siw_qp.c` implements generic QP state management, socket data/write callbacks after RDMA mode, iWARP message metadata, transition into RTS, termination packet setup, work completion production, SQ/RQ flushing, QP xarray insertion, and final QP cleanup.

## Important APIs/Data Structures
- `iwarp_pktinfo[]` maps each RDMAP opcode to header length, base control fields, MPA length, and RX data handler.
- `siw_qp_llp_data_ready()`, `siw_qp_llp_write_space()`, and `siw_qp_llp_close()` handle socket callbacks and close transitions once a QP owns the socket.
- `siw_qp_mpa_rts()` creates a synthetic zero-length read/write WQE for MPA v2 peer-to-peer RTR negotiation.
- `siw_qp_modify()` and state-specific helpers move QPs among IDLE/RTR/RTS/CLOSING/TERMINATE/ERROR and apply access flags.
- `siw_init_terminate()`, `siw_send_terminate()`, `siw_tagged_error()`, and `siw_rdmap_error()` support protocol error reporting.
- `siw_activate_tx()`, `siw_read_to_orq()`, and `siw_activate_tx_from_sq()` select the next active TX WQE from SQ or IRQ and maintain ORQ fences.
- `siw_sqe_complete()` and `siw_rqe_complete()` produce CQEs and trigger one-shot CQ notifications.
- `siw_sq_flush()`, `siw_rq_flush()`, `siw_qp_add()`, and `siw_free_qp()` manage teardown.

## Control Flow
After CM associates a socket and transitions a QP to RTS, RX socket callbacks call `tcp_read_sock()` into `siw_tcp_rx_data()`, while write-space callbacks restart SQ processing. QP modification validates required LLP and MPA attributes for RTS, initializes DDP message sequence numbers, allocates ORQ/IRQ read queues, enables CRC if negotiated, and stores the socket. Closing or error transitions suspend RX/TX, flush queues, and drop the CM connection.

The TX activator prefers inbound READ response work from IRQ but limits IRQ bursts when SQ work is pending to avoid SQ starvation. Outbound READ requests are copied into ORQ before transmission so loopback READ responses can match them immediately. Completion production writes CQEs under the CQ lock, recycles SQE/RQE flags, advances CQ producer index, and invokes completion handlers when notify state requires it. Flush paths complete outstanding ORQ, active WQEs, SQEs, and RQEs with flush status while avoiding locks already covered by QP state write lock.

## Dependencies
This file depends on Linux TCP callbacks, scatterlist/llist support, barriers, SIW memory helpers, SIW verbs event helpers, and CM functions for CEP references and connection drop. It shares protocol constants and header layouts from `iwarp.h` through `siw.h`.

## Integration Points
`siw_cm.c` calls `siw_qp_modify()`, `siw_qp_mpa_rts()`, and QP socket association paths during MPA establishment and teardown. `siw_verbs.c` calls QP ref functions, create/destroy flows, modify wrappers, and post paths that eventually activate TX. `siw_qp_rx.c` consumes `iwarp_pktinfo[]` and completion helpers. `siw_qp_tx.c` runs work selected by `siw_activate_tx()`.

## Risks
State transitions depend on callers holding `state_lock`; missing that lock can race socket close, flush, and post operations. ORQ handling is sensitive because loopback responses can arrive before the outbound read send path returns. CQ overflow raises async CQ error, but the failed completion can leave higher-level work ordering complicated. Flush paths must release cached memory references correctly for every opcode. `siw_free_qp()` completes destruction after dropping xarray/list entries and TX CPU accounting, so stray krefs or queued TX work can delay destroy.

## Test/Build Signals
Build signals include consistency between `iwarp_pktinfo[]` and RDMAP opcode constants. Runtime signals include connection transition to RTS, socket close while work is active, READ/READ_RESPONSE ORQ matching, CQ notification modes, SQ/RQ flush during QP error and destroy, local and remote terminate generation, and no QP leaks after heavy connect/disconnect loops.
