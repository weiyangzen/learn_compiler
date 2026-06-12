# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_comp.c

## Purpose
`rxe_comp.c` implements the RXE requester completion state machine. It consumes ACK/response packets, completes send WQEs, handles read/atomic response data, manages retry/RNR behavior, posts send completions, and flushes queues on QP error/reset.

## Important APIs/Data Structures
Externally visible functions are `retransmit_timer`, `rxe_comp_queue_pkt`, and `rxe_completer`. Important local pieces include `enum comp_state`, RNR timeout tables, `struct rxe_qp::comp`, `struct rxe_qp::req`, `struct rxe_send_wqe`, `struct rxe_pkt_info`, `struct rxe_cqe`, and WQE state values such as `wqe_state_posted`, `pending`, `done`, and `error`.

## Control Flow
Response packets are queued to `qp->resp_pkts` and the send task is scheduled. `rxe_completer` first handles invalid/error/reset QPs by draining response packets and flushing SQ entries. Normal flow starts at `COMPST_GET_ACK`, dequeues a packet if present, finds the SQ head WQE, checks PSN ordering, validates ACK/NAK opcode and AETH syndrome, copies read or atomic response data into local SGEs, completes ACKed WQEs, updates `comp.psn`/opcode, and frees consumed packets. Retry states set requester retry flags when retry counts allow, or post error completions and move the QP to error. RNR NAK handling arms `rnr_nak_timer` and pauses requester retry until the timer fires.

## Dependencies
The file depends on skbuff queues, RXE queue and task helpers, packet header helpers from `rxe_hdr.h`, MR copy helpers via `copy_data`, CQ posting via `rxe_cq_post`, QP error handling, timers, and hardware counters.

## Integration Points
It is one side of RXE's request/response pipeline, coordinating with requester, responder, sender, CQ, MR, and QP state code. `retransmit_timer` schedules the send task, and `rxe_comp_queue_pkt` is called by receive/response paths when ACKs arrive.

## Risks
The state machine is sensitive to PSN wrap, duplicate ACKs, partial read responses, retry counters, and concurrent QP teardown. There is an in-code TODO near RNR timer protection from destroy-QP, marking a lifecycle concern. CQ-full behavior during flush can suppress further notifications. Incorrect packet ref cleanup would leak skbs, QP refs, or IB device refs.

## Test/Build Signals
Signals include RC send/write/read/atomic completions, signaled and unsignaled completions, retry timeout, retry exceeded, RNR retry, RNR retry exceeded, NAK error syndromes, SQ drain event, QP error flushing, CQ-full behavior, and counter increments such as `RXE_CNT_COMP_RETRY` and `RXE_CNT_RCV_RNR`.
