# Research: sources/linux/drivers/infiniband/hw/cxgb4/ev.c

## Purpose

`ev.c` handles iw_cxgb4 asynchronous events. It dispatches hardware error CQEs to the affected QP/CQ, maps T4 error statuses to RDMA async events, transitions QPs to terminate on relevant errors, logs detailed CQE/TPTE diagnostics, and invokes CQ completion callbacks for async CQ notifications.

## Important APIs/Data Structures

- `c4iw_ev_dispatch(struct c4iw_dev *dev, struct t4_cqe *err_cqe)` handles asynchronous error CQEs.
- `c4iw_ev_handler(struct c4iw_dev *dev, u32 qid)` handles async notification queue IDs from the ULD RX path.
- `post_qp_event()` emits `struct ib_event` callbacks and optionally calls the CQ completion handler if the CQ had been armed.
- `dump_err_cqe()` logs CQE fields and raw CQE words; `print_tpte()` reads and logs the TPTE for offending STAGs on ingress RDMA WRITE/READ_RESP errors.
- QP and CQ lookup uses `dev->qps`, `dev->cqs`, `get_chp()`, and refcount helpers.

## Control Flow

For error CQEs, `c4iw_ev_dispatch()` locks `dev->qps`, looks up the QP by `CQE_QPID()`, selects the send or receive CQ from QP attributes based on CQE type, and obtains a CQ pointer. It references both QP and CQ before dropping the xarray lock.

Ingress RDMA WRITE errors are immediately posted as `IB_EVENT_QP_REQ_ERR`. Other statuses are grouped into access errors, device-fatal errors, QP-fatal errors, or an unknown-status fallback. `post_qp_event()` logs the CQE, moves an RTS QP to `C4IW_QP_STATE_TERMINATE`, fills an `ib_event`, invokes the QP event handler or CQ event target, and if the CQ was armed, clears the armed state and invokes the CQ completion handler under `comp_handler_lock`.

For async queue notifications, `c4iw_ev_handler()` looks up the CQ by qid in `dev->cqs`, references it, clears CQ armed state, calls the CQ completion handler, and drops the CQ reference. Unknown qids are debug-logged and ignored.

## Dependencies

This file depends on CQE parsing macros and T4 error constants from local t4/Chelsio headers, xarray locking from Linux, RDMA `ib_event` types and callbacks, `c4iw_modify_qp()` for QP termination, and `cxgb4_read_tpte()` for TPTE diagnostics.

## Integration Points

- `device.c` calls `c4iw_ev_handler()` when `c4iw_uld_rx_handler()` receives `CXGB4_MSG_AN`.
- Firmware/CPL paths can call `c4iw_ev_dispatch()` for FW6 CQE async errors through CM deferred handlers.
- CQ lifetime integrates with `c4iw_cq_rem_ref()` from `cq.c`.
- QP lifetime integrates with `c4iw_qp_add_ref()` and `c4iw_qp_rem_ref()`.
- MR diagnostics integrate indirectly with memory registration by reading TPTE state for offending STAGs.

## Risks

- `post_qp_event()` invokes `qhp->ibqp.event_handler` without a local null check for non-CQ events; QP setup must ensure this callback is valid when async errors are delivered.
- CQ completion handler invocation assumes `ibcq.comp_handler` is valid and protected sufficiently by `comp_handler_lock`.
- Locking in `c4iw_ev_dispatch()` references both QP and CQ while holding `dev->qps`; consistency depends on CQ/QP xarray removal and refcount ordering elsewhere.
- Error-status mapping directly affects upper-layer recovery behavior; misclassified status can convert a QP-fatal condition into an access or device-fatal event.
- TPTE diagnostic reads may fail and only log errors; diagnostics must not alter event dispatch outcome.

## Test/Build Signals

- Build should catch CQE macro, event enum, and callback signature mismatches.
- Runtime tests should inject or simulate T4 access, bounds, CRC/marker, MSN, out-of-RQE, internal/ECC, and unknown statuses and verify the delivered `ib_event`.
- CQ async notification tests should arm a CQ, deliver a qid notification, and verify a single completion callback with the armed state cleared.
- Lifetime tests should destroy QPs/CQs while async events are possible and verify references prevent use-after-free and destruction eventually completes.
