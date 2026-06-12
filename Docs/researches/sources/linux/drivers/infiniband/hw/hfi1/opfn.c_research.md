# Research: sources/linux/drivers/infiniband/hw/hfi1/opfn.c

## Purpose
`opfn.c` implements Omni-Path Feature Negotiation for HFI1 RC QPs. It negotiates extended HFI features, currently TID RDMA, by using an OPFN-marked RC atomic operation and a per-QP state machine backed by a high-priority workqueue.

## Important APIs and Data Structures
- `struct hfi1_opfn_type` holds feature-specific callbacks for request generation, response generation, reply handling, and error cleanup.
- `hfi1_opfn_handlers[]` maps `STL_VERBS_EXTD_TID_RDMA` to TID RDMA negotiation callbacks.
- `opfn_trigger_conn_request()` observes the BTH extended bit and starts negotiation when OPFN is enabled and the QP is RTS.
- `opfn_qp_init()` updates retry/timeout state and marks TID RDMA as requested when an RC QP transitions to RTS with a supported MTU.
- `opfn_conn_response()`, `opfn_conn_reply()`, and `opfn_conn_error()` process incoming request/response/error events.
- `opfn_init()` and `opfn_exit()` create and destroy the OPFN workqueue.

## Control Flow
- When a QP sees the extended BTH bit for the first time, `opfn_trigger_conn_request()` sets `priv->opfn.extended` and calls `opfn_conn_request()` if the QP is RTS.
- `opfn_conn_request()` selects the first requested but incomplete capability, asks the feature handler to produce data, encodes the capability in the low nibble, and posts an `IB_WR_OPFN` atomic work request to `HFI1_VERBS_E_ATOMIC_VADDR`.
- If posting fails unexpectedly, the current request is cleared and another request is scheduled.
- Incoming OPFN requests call `opfn_conn_response()`, which invokes the feature response callback and stores response data in the ACK entry.
- Incoming replies call `opfn_conn_reply()`, verify they match the in-progress capability, invoke the reply callback, mark completion on success, and clear the current capability.
- QP error handling invalidates completed features, calls feature error callbacks, and resets OPFN state.

## Dependencies
- Includes `hfi.h`, `trace.h`, `qp.h`, and `opfn.h`.
- Depends on TID RDMA callbacks declared outside this file and on RDMAVT QP/private structures.
- Uses RDMA verbs posting through `ib_post_send()` and the reserved work request opcode defined in `opfn.h`.
- Uses Linux workqueue and spinlock APIs.

## Integration Points
- RC receive and ACK paths call OPFN response/reply/error helpers as OPFN packets are observed.
- QP modify/init paths call `opfn_qp_init()` as QPs move toward RTS.
- TID RDMA code plugs into OPFN through the handler table.
- Workqueue scheduling avoids recursively taking the QP send lock when OPFN work is triggered while QP locks are held.

## Risks
- OPFN encodes capability code in the low four bits of the 64-bit payload; feature data must preserve that field.
- Locking is split around `ib_post_send()` to avoid sleeping or recursive locking; state must be revalidated through `curr`, `requested`, and `completed`.
- The handler table currently has one feature; new features must keep code values within `STL_VERBS_EXTD_MAX` and provide consistent callbacks.
- Workqueue creation failure disables OPFN initialization, so callers must propagate `opfn_init()` errors.

## Test and Build Signals
- Build signals include TID RDMA callback availability, RDMAVT QP field compatibility, and `IB_WR_RESERVED3` availability.
- Runtime tests should cover RC QP transition to RTS, receipt of the BTH extended bit, successful TID RDMA negotiation, post-send failure retry, duplicate negotiation after peer reset, and QP error cleanup.
- Tracepoints in this file provide useful negotiation state and payload diagnostics.
