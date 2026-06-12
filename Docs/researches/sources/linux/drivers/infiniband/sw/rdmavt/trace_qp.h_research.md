# Research: sources/linux/drivers/infiniband/sw/rdmavt/trace_qp.h

## Purpose
`trace_qp.h` declares RDMAVT queue pair tracepoints for QP hash insertion/removal and RNR NAK timer lifecycle.

## Important APIs/Data Structures
It defines `rvt_qphash_template` for `rvt_qpinsert` and `rvt_qpremove`, and `rvt_rnrnak_template` for `rvt_rnrnak_add`, `rvt_rnrnak_timeout`, and `rvt_rnrnak_stop`. Fields include device name, QPN, hash bucket, RNR hrtimer address, QP send flags, and timeout in microseconds.

## Control Flow
The file uses tracepoint event templates and `DEFINE_EVENT`. Runtime code in `qp.c` emits QP hash events during insertion/removal and RNR events when starting, firing, or stopping the RNR timer.

## Dependencies
It depends on Linux tracepoint headers, RDMA verbs, `<rdma/rdmavt_qp.h>`, shared RDMAVT trace macros, and QP fields such as `ibqp.qp_num`, `s_rnr_timer`, and `s_flags`.

## Integration Points
`qp.c` calls these tracepoints from QP table management and RNR timer helpers. The trace system name is `rvt_qp`, and definitions are emitted through the trace include path used by `trace.c`.

## Risks
Trace output is only as safe as the QP pointer lifetime at the call site. Hash bucket values are meaningful only for non-special QPs; QP0/QP1 are handled separately in lookup tables. Changing QP timer fields would require trace field updates.

## Test/Build Signals
Build success validates trace definitions. Runtime signals are visible when QPs move into/out of hash tables and when RC RNR retry timers are scheduled, stopped, or expire.
