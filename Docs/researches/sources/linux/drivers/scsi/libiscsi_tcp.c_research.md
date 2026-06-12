# Research: sources/linux/drivers/scsi/libiscsi_tcp.c

## Purpose

`libiscsi_tcp.c` implements the shared iSCSI-over-TCP data path. It provides segment mapping/copying, header and data digest calculation, receive PDU parsing, R2T handling, Data-In validation, Data-Out transmission sequencing, connection setup, per-task R2T pool management, and TCP connection statistics for transports layered on `iscsi_tcp.h`.

## Important APIs/Data Structures

- Segment helpers: `iscsi_tcp_segment_unmap()`, `iscsi_tcp_segment_done()`, `iscsi_segment_init_linear()`, `iscsi_segment_seek_sg()`, `iscsi_tcp_hdr_recv_prep()`, and internal `iscsi_tcp_segment_map()`.
- Digest helpers: `iscsi_tcp_dgst_header()` and internal CRC32C update paths over linear buffers and scatterlists.
- Receive entry point: `iscsi_tcp_recv_skb()` consumes bytes from an skb, updates the active `struct iscsi_segment`, invokes segment completion callbacks, and reports status via `ISCSI_TCP_*` codes.
- Task datapath: `iscsi_tcp_task_init()`, `iscsi_tcp_task_xmit()`, `iscsi_tcp_cleanup_task()`, internal `iscsi_tcp_data_in()`, `iscsi_tcp_r2t_rsp()`, and `iscsi_tcp_get_curr_r2t()`.
- Connection/pool APIs: `iscsi_tcp_conn_setup()`, `iscsi_tcp_conn_teardown()`, `iscsi_tcp_r2tpool_alloc()`, `iscsi_tcp_r2tpool_free()`, `iscsi_tcp_set_max_r2t()`, and `iscsi_tcp_conn_get_stats()`.
- Core state lives in `struct iscsi_tcp_conn`, `struct iscsi_tcp_task`, `struct iscsi_segment`, `struct iscsi_r2t_info`, and the generic `struct iscsi_conn`/`struct iscsi_task` from `libiscsi`.

## Control Flow

Receive processing starts with `iscsi_tcp_hdr_recv_prep()` preparing the input segment for the next Basic Header Segment. `iscsi_tcp_recv_skb()` iterates over skb bytes with `skb_seq_read()`, copies data into the active segment, updates CRC state when enabled, handles pad and digest bytes through `iscsi_tcp_segment_done()`, and calls the segment `done` callback when a header or data segment is complete.

Header completion validates or dispatches incoming PDUs. Data-In PDUs call `iscsi_tcp_data_in()` to validate DataSN and data offsets before wiring the segment to the SCSI command buffer. R2T PDUs call `iscsi_tcp_r2t_rsp()`, which finds the command task, checks direction, validates R2TSN, length, offset, and session state, allocates an R2T object from the per-task pool, queues it to the transmit side, and schedules transmit work.

Transmit processing is driven by generic `libiscsi` calling `iscsi_tcp_task_xmit()`. The function first flushes any pending PDU via the transport's `xmit_pdu()` hook. For write commands, it chooses unsolicited data or the next queued R2T, allocates a Data-Out PDU, calls `iscsi_prep_data_out_pdu()`, initializes the PDU payload over the SCSI scatterlist, advances R2T sent counters, and loops until no more immediate data can be sent.

Task initialization resets TCP-specific sequence state and initializes the first PDU with optional immediate data. Cleanup returns any outstanding R2T objects to the pool and clears task-local state so reused tasks do not inherit stale queues.

## Dependencies

The file depends on CRC32C, skb sequence access, scatterlist mapping, highmem page mapping APIs, SCSI command structures, iSCSI transport class interfaces, and the generic `libiscsi` task/session API. The actual socket send/receive integration is still supplied by a transport through `struct iscsi_transport` callbacks and the definitions in `iscsi_tcp.h`.

## Integration Points

- Generic iSCSI library: receives tasks from `libiscsi.c`, uses `iscsi_update_cmdsn()`, `iscsi_prep_data_out_pdu()`, `iscsi_conn_queue_xmit()`, and failure reporting through `iscsi_conn_failure()`.
- TCP transport driver: calls `iscsi_tcp_recv_skb()` from its data-ready path and supplies `init_pdu`, `alloc_pdu`, and `xmit_pdu` callbacks.
- SCSI scatter/gather layer: maps command data buffers for Data-In and Data-Out, including highmem handling and zero-copy transmit eligibility.
- iSCSI protocol negotiation: header/data digests, max R2T, burst limits, DataSN/R2TSN, and pad handling are enforced here.

## Risks

- Segment state is reentrant and reused across skb boundaries; off-by-one errors in `copied`, `total_copied`, padding, or digest splicing can desynchronize the PDU stream.
- Page mapping choices differ between receive, send, highmem, slab, and sendpage-safe pages. Incorrect map/unmap handling can leak mappings or violate usercopy assumptions.
- R2T queueing spans receive and transmit locks. Pool exhaustion or stale queued R2Ts can indicate target protocol violations or driver leaks.
- DataSN, R2TSN, length, and offset validation protects against malformed targets; weakening these checks risks writing outside command buffers or corrupting task state.
- `iscsi_tcp_set_max_r2t()` frees and reallocates per-task pools after negotiation; callers must ensure no active commands depend on the old pools.

## Test/Build Signals

- Successful build of the TCP iSCSI library with CRC32C and SCSI/iSCSI transport headers is the first signal.
- Runtime coverage should include login, reads with header/data digest enabled and disabled, writes with immediate, unsolicited, and solicited R2T data, large scatterlists, highmem-backed I/O, and partial skb delivery.
- Error-path tests should exercise malformed DataSN/R2TSN, excessive R2Ts, bad offsets/lengths, digest failures, RX suspension, connection failure, and max R2T renegotiation.
- Connection stats from `iscsi_tcp_conn_get_stats()` provide coarse confirmation that command, data, R2T, and byte counters are moving as expected.
