# Research: sources/linux/drivers/infiniband/hw/hfi1/trace_rc.h

## Purpose

`trace_rc.h` declares tracepoints for reliable connection QP progress, ACK processing, receive errors, and completions. It captures key send and receive PSN fields so RC protocol movement can be inspected.

## Important APIs/Data Structures

- `TRACE_SYSTEM hfi1_rc` names this trace family.
- `DECLARE_EVENT_CLASS(hfi1_rc_template)` records device, QP number, send flags, an event PSN, send-side PSNs, send-in-progress high PSN, and receive PSN.
- `DEFINE_EVENT(hfi1_sendcomplete)` records send completion progress.
- `DEFINE_EVENT(hfi1_ack)` records ACK handling progress.
- `DEFINE_EVENT(hfi1_rcv_error)` records receive-side RC errors.
- `DEFINE_EVENT(hfi1_rc_completion)` records RC completion.
- `DECLARE_EVENT_CLASS(hfi1_rc_ack_template)` records device, QP, AETH, PSN, WQE opcode, and WQE PSN range.
- `DEFINE_EVENT(hfi1_rc_ack_do)` records `do_rc_ack()`-style ACK processing.

## Control Flow

Callers pass a `struct rvt_qp *` and a PSN for the generic RC events. The tracepoint snapshots QP state under the caller's synchronization and prints a single line with send and receive PSN positions. ACK-specific callers also pass AETH and WQE pointers so the trace can correlate protocol ACK data with the work request being advanced.

## Dependencies

- Includes Linux tracepoint and trace sequence headers plus `hfi.h`.
- Uses `DD_DEV_ENTRY()` and `DD_DEV_ASSIGN()` with `dd_from_ibdev(qp->ibqp.device)`.
- Depends on `struct rvt_qp` fields `s_flags`, `s_psn`, `s_next_psn`, `s_sending_psn`, `s_sending_hpsn`, and `r_psn`.
- Depends on `struct rvt_swqe` fields `wr.opcode`, `psn`, and `lpsn`.

## Integration Points

- Normal RC send and receive logic can emit these events.
- `tid_rdma.c` emits `trace_hfi1_ack()` and RC-related traces when TID RDMA responses or ACKs advance normal RC state.
- ACK diagnostics are useful for both normal RC requests and TID RDMA requests because TID RDMA still coordinates with the RC ACK machinery.

## Risks

- Trace values are snapshots and may represent intermediate state if emitted around state transitions.
- ACK template assumes a valid WQE pointer; callers must not pass an already freed or unrelated WQE.
- TID RDMA changes QP-private flags separately from `qp->s_flags`, so RC trace output alone may not fully explain TID stalls.

## Test/Build Signals

- Build signals include valid rdmavt QP/WQE field names and device helper macros.
- Runtime signals include monotonic or intentionally rewound PSN movement during retry, visible ACK AETH values, and alignment between WQE PSN ranges and completion events.
