# Research: sources/linux/net/rds/ib_send.c

## Purpose
`ib_send.c` implements RDS/IB transmission for normal RDS messages, RDMA read/write operations, and atomic operations. It maps message buffers to IB SGEs, posts send WR chains, handles completions, manages flow-control credits, and unmaps transport resources.

## Important APIs/Data Structures
Important APIs are `rds_ib_send_init_ring`, `rds_ib_send_clear_ring`, `rds_ib_send_cqe_handler`, `rds_ib_send_grab_credits`, `rds_ib_send_add_credits`, `rds_ib_advertise_credits`, `rds_ib_xmit`, `rds_ib_xmit_atomic`, `rds_ib_xmit_rdma`, and `rds_ib_xmit_path_complete`. Key structures are `struct rds_ib_send_work`, `struct rm_data_op`, `struct rm_rdma_op`, `struct rm_atomic_op`, `struct rds_message`, and the send ring in `struct rds_ib_connection`.

## Control Flow
Normal sends reserve ring slots based on message fragments, optionally grab flow-control credits, map the message scatterlist on first use, finalize extension headers and checksum, populate one IB SEND WR per fragment, and post a WR chain. Completion translates the completed WR id into a count, unmaps each operation by opcode, releases message references, wakes flush waiters on final operation completion, frees ring slots, and reschedules send work if the low-level ring was full. RDMA and atomic paths build separate WR chains and give ownership of completion-sensitive operations to the final WR.

## Dependencies
This file includes `rds_single_path.h`, `rds.h`, `ib.h`, and `ib_mr.h`. It depends on `ib_ring.c` accounting, ACK helpers from `ib_recv.c`, message extension/checksum helpers from `message.c`/`rds.h`, and RDMA completion callbacks declared in `rds.h`.

## Integration Points
Core send code calls the transport `.xmit`, `.xmit_rdma`, and `.xmit_atomic` callbacks. Receive-side ACK/credit processing calls `rds_ib_send_add_credits`; receive refill calls `rds_ib_advertise_credits`; ACK-only WR completions are routed back to `rds_ib_ack_send_complete`.

## Risks
Partial-post and rollback paths are subtle because ring slots, credits, DMA mappings, signaled-send counters, and message refs must remain consistent. The send code assumes `ib_post_send` failure reports the first WR as failed. Flow control with withheld last credit must avoid both peers exhausting send credits. ODP RDMA uses virtual addresses and transport lkeys instead of DMA-mapped SG addresses.

## Test/Build Signals
Build signals include IB WR opcode coverage and successful linkage to RDMA/atomic completion callbacks. Runtime signals include `s_ib_tx_ring_full`, `s_ib_tx_throttle`, `s_ib_tx_sg_mapping_failure`, `s_ib_tx_stalled`, credit update counters, RDMA byte counters, and absence of negative `i_signaled_sends` assertions.
