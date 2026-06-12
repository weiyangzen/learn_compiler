# Research: sources/linux/net/rds/send.c

## Purpose
This file implements the core RDS transmit path: queuing user messages, driving transport `xmit` callbacks, tracking retransmission state, handling send completions, and emitting small control probes used for ping/pong and multipath negotiation. It is transport-neutral but assumes the selected `struct rds_transport` supplies the actual data, RDMA, and atomic transmit operations.

## Important APIs and Data Structures
- `rds_sendmsg()` is the socket send entry point. It validates destination addresses, parses RDS control messages, allocates an `rds_message`, finds or creates an `rds_connection`, queues the message, and kicks transmit.
- `rds_send_xmit()` is the main connection-path drain loop. It serializes with `RDS_IN_XMIT`, pulls messages from `cp_send_queue`, moves them to `cp_retrans`, sends optional RDMA/atomic/data operations, and applies batching via `send_batch_count`.
- `rds_send_path_reset()`, `rds_send_path_drop_acked()`, `rds_send_drop_acked()`, and `rds_send_drop_to()` maintain the send/retransmit queues and socket send-buffer accounting.
- `rds_rdma_send_complete()`, `rds_atomic_send_complete()`, and `__rds_send_complete()` move RDMA/atomic notifiers to the socket notify queue.
- `rds_send_probe()`, `rds_send_ping()`, and `rds_send_pong()` create zero-length RDS control messages, including multipath extensions such as `RDS_EXTHDR_NPATHS`, `RDS_EXTHDR_GEN_NUM`, and `RDS_EXTHDR_SPORT_IDX`.
- Key state lives in `struct rds_sock`, `struct rds_connection`, `struct rds_conn_path`, `struct rds_message`, `struct rm_rdma_op`, and `struct rm_atomic_op`.

## Control Flow
`rds_sendmsg()` rejects unsupported flags and invalid IPv4/IPv6 destinations, enforces bound/source compatibility, counts payload and RDMA bytes, computes message storage with `rds_rm_size()`, copies or pins payload pages, then creates or reuses an outgoing connection. It selects a path with `RDS_MPATH_HASH()` for multipath transports, parses control messages through `rds_cmsg_send()`, waits on congestion, and loops on `rds_send_queue_rm()` until send-buffer space is available or timeout/nonblocking failure occurs. Once queued, it calls `rds_send_xmit()` and schedules send work if the transport asks for retry.

`rds_send_xmit()` permits one transmitter per path. It optionally emits queued congestion-map updates, grabs the next queued message, marks ACK-required messages according to `rds_sysctl_max_unacked_packets` and `rds_sysctl_max_unacked_bytes`, runs RDMA/atomic operations before data, then calls transport `xmit()` with current header/scatterlist offsets. Partial sends update `cp_xmit_hdr_off`, `cp_xmit_sg`, and `cp_xmit_data_off`; completed messages clear path transmit state and drop the transmit reference. The loop exits on lack of progress, errors, a batch limit, or multipath lane-0 catch-up requirements.

ACK handling moves acknowledged retransmit entries to a private list under `cp_lock`, clears `RDS_MSG_ON_CONN`, then removes them from socket state with `rds_send_remove_from_sock()`. This keeps socket send-buffer accounting and notifier delivery outside the connection lock.

## Dependencies
The file depends on RDS core declarations in `rds.h`, Linux socket and scatterlist APIs, IPv4/IPv6 helpers, and transport callbacks in `struct rds_transport`. It consumes sysctl globals from `sysctl.c`, stats counters from `stats.c`, congestion-map helpers, RDMA/atomic control-message helpers, connection creation and path-state helpers, and delayed workqueues initialized by `threads.c`.

## Integration Points
Transports call `rds_send_path_drop_acked()` to retire messages when wire-level ACK evidence is available; TCP uses a transport-specific `is_acked` function based on TCP sequence numbers. Socket code calls `rds_sendmsg()` through RDS protocol operations. Connection teardown calls `rds_send_path_reset()` and `rds_send_drop_to()`. Multipath TCP negotiation is initiated by `rds_send_ping()` and the probe extensions added here.

## Risks
The transmit path is concurrency-heavy: `RDS_IN_XMIT`, `cp_lock`, `rs_lock`, and `m_rs_lock` protect different ownership edges, and lock-order mistakes can race socket removal, ACK processing, or shutdown. RDMA retransmission is intentionally restricted because stale memory-region keys can break lower transports. The `same_rm` stuck-message guard and batching prevent soft lockups but may hide transport progress bugs as retry churn. Multipath fanout depends on lane-0 catch-up and source-port/path negotiation; bad ordering can produce out-of-order delivery.

## Test and Build Signals
Build coverage requires RDS core plus at least one transport implementing `xmit`; TCP coverage also exercises zero-copy checks and `rds_tcp_is_acked()`. Useful runtime signals are RDS counters such as `send_queued`, `send_queue_full`, `send_ack_required`, `send_stuck_rm`, `mprds_catchup_tx0_retries`, RDMA/atomic notifier delivery, congestion wait behavior, and successful ping/pong or multipath probe exchange.
