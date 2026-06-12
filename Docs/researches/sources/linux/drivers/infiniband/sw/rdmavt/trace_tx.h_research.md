# Research: sources/linux/drivers/infiniband/sw/rdmavt/trace_tx.h

## Purpose
`trace_tx.h` declares RDMAVT transmit-side tracepoints for send work request posting and send completion.

## Important APIs/Data Structures
It defines WR opcode symbolic formatting, `rvt_post_one_wr`, and `rvt_qp_send_completion` trace events. Captured fields include WQE pointer, WR ID, send flags, QPN, QP type, PSN/lPSN, SSN, length, opcode, SQ size/availability/head/last, process ID, and SGE counts.

## Control Flow
The header is declarative. `qp.c` emits `trace_rvt_post_one_wr` after building and queuing a SWQE, and `trace_rvt_qp_send_completion` before completing a SWQE.

## Dependencies
It depends on Linux tracepoint headers, RDMA verbs, `<rdma/rdmavt_qp.h>`, and shared RDMAVT device trace macros. It reads `struct rvt_qp` and `struct rvt_swqe` fields.

## Integration Points
The trace system is `rvt_tx`. It gives visibility into `rvt_post_send`, driver send scheduling, and completion interactions with CQ code.

## Risks
Trace output includes queue indices and PSNs that can wrap; consumers need RDMA-aware interpretation. The event field set assumes WQE fields have been fully initialized before tracing. Adding new WR opcodes requires updating symbolic printing for readable traces.

## Test/Build Signals
Build success validates trace definitions. Runtime signals include trace entries for posting send WRs and completion generation under signaled and unsignaled send workloads.
