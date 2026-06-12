# Research: sources/linux/drivers/infiniband/hw/hfi1/trace_iowait.h

## Purpose

`trace_iowait.h` declares tracepoints for setting and clearing HFI1 iowait flags. It helps diagnose why a QP is waiting for transmit or protocol progress and which flag transition occurred.

## Important APIs/Data Structures

- `TRACE_SYSTEM hfi1_iowait` names this trace family.
- `DECLARE_EVENT_CLASS(hfi1_iowait_template)` records the iowait object address, current wait flags, the specific flag bit being changed, and the owning QP number.
- `DEFINE_EVENT(hfi1_iowait_set)` instantiates the set event.
- `DEFINE_EVENT(hfi1_iowait_clear)` instantiates the clear event.

## Control Flow

Callers pass an `struct iowait *` and a flag index. The trace event captures `wait->flags`, converts the flag index into a bit value with `1 << flag`, derives the QP through `iowait_to_qp(wait)`, and prints the iowait address, QP number, current flags, and changed bit.

## Dependencies

- Includes Linux tracepoint support, `iowait.h`, and `verbs.h`.
- Depends on `struct iowait`, `iowait_to_qp()`, and the embedded `rvt_qp`/`ibqp.qp_num` relationship.
- Included by `trace.h` and instantiated through `trace.c`.

## Integration Points

- Normal IB send and TID RDMA send paths can use these events when setting pending work flags.
- In `tid_rdma.c`, TID send scheduling uses iowait flags such as pending TID work when transmit resources are unavailable; these tracepoints are the generic visibility hook for those transitions.

## Risks

- The event assumes `flag` is a bit index small enough for `1 << flag`; oversized values would produce misleading output.
- The event dereferences `iowait_to_qp(wait)`, so callers must only trace initialized iowait objects still associated with a QP.
- Captured `wait->flags` is a snapshot and may change immediately after the tracepoint on another CPU.

## Test/Build Signals

- Build signals include available `iowait_to_qp()` and `struct iowait` fields.
- Runtime signals include paired set/clear events for wait flags and QP numbers matching the send or TID path under inspection.
