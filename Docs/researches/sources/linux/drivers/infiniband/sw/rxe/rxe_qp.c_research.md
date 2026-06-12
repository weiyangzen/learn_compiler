# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_qp.c

## Purpose
`rxe_qp.c` implements RXE queue pair validation, initialization, modification, reset/error handling, query conversion, and cleanup. It ties together PDs, CQs, optional SRQs, SQ/RQ queues, UDP send sockets, timers, and requester/responder tasks.

## Important APIs/Data Structures
- `rxe_qp_chk_init()` and `rxe_qp_chk_attr()` validate create and modify attributes.
- `rxe_qp_from_init()` constructs a QP from RDMA core init attributes.
- `rxe_qp_from_attr()` applies modify-QP attributes and state transitions.
- `rxe_qp_to_init()` and `rxe_qp_to_attr()` answer query-QP calls.
- `rxe_qp_error()`, `rxe_qp_chk_destroy()`, and `rxe_qp_cleanup()` handle error and destruction paths.
- Internal helpers initialize SQ/RQ queues, send sockets, timers, responder resources, and task wrappers.

## Control Flow
Create-QP first takes references on PD/CQs/SRQ, initializes common fields, creates a kernel UDP socket, allocates the send queue, initializes receive resources or an RQ, and sets QP state to RESET. Modify-QP validates state transitions with RDMA core helpers, applies state-specific actions such as reset, SQ drain, or error, then updates attributes like AVs, MTU, PSNs, retry counts, timeouts, and RDMA atomic depths. Cleanup disables tasks, drains requester/responder logic directly, releases queues, refs, responder resources, timers, and the socket.

## Dependencies
This file depends on RXE queues, tasks, requester/responder/completer functions, RDMA core QP state validation, kernel sockets, timers, net route cache, and object pools.

## Integration Points
`rxe_verbs.c` calls these helpers from create/modify/query/destroy QP verbs. `rxe_req.c` and `rxe_resp.c` run through QP task structures. `rxe_net.c` uses QP socket and route state during transmit.

## Risks
QP lifetime is one of the highest-risk areas: tasks, timers, SKB destructors, socket refs, and pool refs all interact. State transitions must block invalid sends or receives while allowing flush behavior. Error cleanup calls requester/responder functions directly after task cleanup, so those functions must tolerate teardown state.

## Test/Build Signals
Tests should cover all supported QP types, create failure rollback, RESET/INIT/RTR/RTS/SQD/ERR transitions, SQ drain notifications, RC timers, QP destruction with multicast attachments, and teardown while SKBs or packets are pending.
