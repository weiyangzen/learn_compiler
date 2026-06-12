# Research: sources/linux/drivers/infiniband/hw/erdma/erdma_qp.c

## Purpose
This file implements ERDMA QP state transitions and kernel post-send/post-receive paths. It supports iWARP connection-driven state changes, RoCEv2 QP modification, QP reference management, queue reset, SQE/RQE construction for RDMA/send/atomic/MR operations, and doorbell ringing.

## Important APIs/Data Structures
- Public QP/CM helpers include `erdma_qp_llp_close()`, `erdma_get_ibqp()`, `erdma_modify_qp_state_iwarp()`, `erdma_modify_qp_state_rocev2()`, `erdma_qp_get()`, and `erdma_qp_put()`.
- Posting APIs are `erdma_post_send()` and `erdma_post_recv()`.
- `erdma_mod_qp_params_iwarp` and `erdma_mod_qp_params_rocev2` are consumed from related headers to build hardware modify-QP requests.
- Data-path SQE structs from `erdma_hw.h` are filled for send, RDMA read/write, atomics, fast MR registration, and local invalidation.
- Per-QP tables `swr_tbl` and `rwr_tbl` map WQE indexes back to work request IDs for completion polling.

## Control Flow
iWARP state changes are driven by CM. Transition to RTS requires a CEP socket, MPA info, TCP local/peer addresses, TCP sequence numbers, and optional CC negotiation, then posts a modify-QP command. Error, closing, terminate, and idle transitions post stop commands, drop the CM connection when needed, and schedule kernel QP reflush for kernel resources.

RoCEv2 modification packs state, destination QPN, qkey, address vector, SQ/RQ PSNs, and attr mask into a modify-QP command. Reset clears queue producer/consumer indexes, WR tables, queue buffers, and pending CQEs. Error schedules reflush for kernel resources.

Send posting walks a WR chain under the QP lock, checks SQ space, builds one SQE per WR, stores WR IDs, sets signaling/solicited/fence/inline/QPN/opcode fields, fills opcode-specific payloads, copies inline data or SGL entries, computes WQEBB count, updates producer index, and rings the SQ doorbell. Receive posting supports zero or one SGE per RQE, writes the RQE and RQ doorbell record, rings the RQ doorbell, stores WR ID, and advances RQ PI.

## Dependencies
- Depends on `erdma_cm.h` for CEP/socket state, address helpers, and MPA constants.
- Depends on `erdma_verbs.h` for QP/MR/AH wrappers, access conversion, and device helpers.
- Depends on `erdma_cmdq.c` for modify-QP firmware commands.
- Depends on `erdma_cq.c` for removing CQEs on reset.
- Uses RDMA core WR types, TCP socket state, krefs, locks, delayed work, and endian conversion helpers.

## Integration Points
- iWARP CM in `erdma_cm.c` calls QP state transitions during connect, accept, close, and drop.
- CQ polling in `erdma_cq.c` uses QP WR tables and SQ consumer index updated by completions.
- Device ops in `erdma_main.c` expose `post_send`, `post_recv`, `query_qp`, and `modify_qp` through broader verbs code.
- Reflush workqueue allocated in `erdma_main.c` is scheduled from error paths.

## Risks
- SQ space checks compare producer and consumer indexes with 16-bit arithmetic; queue size assumptions must match hardware ring behavior.
- Inline data copies from user-provided kernel WR addresses; invalid inline size or SGE count returns errors before ringing.
- Non-RC QPs only allow send/send-with-imm in this posting path.
- Atomic paths assume at least one SGE and do not separately validate all opcode-specific limits here.
- iWARP RTS transition depends on live TCP socket internals; races with connection teardown are controlled by CM/QP locks and references.

## Test/Build Signals
- Runtime tests should cover iWARP active/passive connection QP transitions, RoCEv2 state modifications, send/recv posting, RDMA read/write, atomics, inline sends, local invalidate, fast MR registration, QP reset, and flush/reflush behavior.
- Failure signals include command queue modify-QP errors, bad WR returned through `bad_send_wr`/`bad_recv_wr`, and scheduled reflush after QP error.
