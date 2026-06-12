# Research: sources/linux/drivers/infiniband/sw/rdmavt/trace_rc.h

## Purpose
`trace_rc.h` declares RDMAVT Reliable Connected tracepoints focused on retry timeout state and PSN tracking.

## Important APIs/Data Structures
It defines `rvt_rc_template` and the event `rvt_rc_timeout`. The trace captures device name, QPN, `s_flags`, caller-provided PSN, send PSN, next PSN, current sending PSN, sending high PSN, and receive PSN.

## Control Flow
The header is declarative. `qp.c` emits `trace_rvt_rc_timeout` when the RC retry timer fires and the driver is asked to restart transmission.

## Dependencies
It depends on Linux tracepoint headers, RDMA verbs, `<rdma/rdmavt_qp.h>`, and shared RDMAVT trace macros. It directly reads several `struct rvt_qp` PSN fields.

## Integration Points
The trace system is `rvt_rc`. It integrates with RC timeout handling in `rvt_rc_timeout` and lower driver restart callbacks through observability of the state just before scheduling send.

## Risks
The tracepoint relies on stable QP field semantics. PSN fields can wrap, so trace consumers must compare with RDMA PSN wrap logic rather than plain integer ordering. Excess tracing in timeout-heavy paths can add diagnostic overhead.

## Test/Build Signals
Build success validates generated tracepoints. Runtime RC retry tests should expose `rvt_rc:rc_timeout` entries with the expected QPN and PSN state.
