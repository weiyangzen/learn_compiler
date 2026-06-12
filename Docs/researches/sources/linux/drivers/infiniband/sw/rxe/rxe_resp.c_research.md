# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_resp.c

## Purpose
`rxe_resp.c` implements the responder side of RXE QPs. It consumes incoming request packets, validates PSN and opcode sequencing, checks receive resources and memory access, executes SEND/WRITE/READ/ATOMIC/FLUSH/ATOMIC_WRITE operations, posts receive completions, sends acknowledgments or errors, handles duplicates, and drains queues on QP teardown.

## Important APIs/Data Structures
- `rxe_resp_queue_pkt()` queues request SKBs and schedules the receive task.
- `rxe_receiver()` runs the responder state machine.
- `enum resp_states` in `rxe_verbs.h` defines the responder state graph.
- `struct resp_res` tracks replayable read, atomic, and flush responder resources.
- Key helpers include `check_psn()`, `check_op_seq()`, `check_resource()`, `check_rkey()`, `execute()`, `read_reply()`, `atomic_reply()`, `atomic_write_reply()`, `process_flush()`, `do_complete()`, `acknowledge()`, and `cleanup()`.

## Control Flow
`rxe_receiver()` exits or drains when the QP is invalid, RESET, or ERR. Otherwise it starts at `RESPST_GET_REQ` and loops through validation states: PSN, opcode sequence, opcode validity, resources, length, and rkey. Execution copies SEND payloads into receive WQEs, writes RDMA data into MRs, starts read replies, performs atomics, or processes flush/atomic-write. Successful receive operations post CQEs, RC operations send ACKs when required, and cleanup dequeues the SKB and drops QP/device refs. Duplicate RC requests replay or re-ACK according to responder resources.

## Dependencies
The file depends on packet header accessors, queues, CQ posting, MR lookup/copy/atomic/flush helpers including ODP variants, QP state, SKB queues, RXE opcode masks, and network transmit for ACK/read responses.

## Integration Points
`rxe_recv.c` queues incoming request packets here. `rxe_qp.c` initializes `recv_task` with `rxe_receiver()`. Requester and completer behavior depends on responder ACKs and replay semantics. Receive completions are posted to CQs managed by verb code.

## Risks
This is a high-risk protocol state machine. PSN wraparound, duplicate replay, responder resource circular buffers, SRQ versus RQ ownership, MR ref handling, and CQ overflow all have correctness and lifetime consequences. Error-class handling must match RC/UC semantics without leaking packets or WQEs.

## Test/Build Signals
Tests should cover in-order and out-of-order RC packets, duplicate sends/writes/reads/atomics, RNR, CQ overflow, SRQ receive consumption, invalid rkeys, length violations, misaligned atomics, flush and atomic write, QP ERR draining, and expected ACK/NAK generation.
