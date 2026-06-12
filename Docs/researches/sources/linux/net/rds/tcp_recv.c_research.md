# Research: sources/linux/net/rds/tcp_recv.c

## Purpose
This file reconstructs RDS incoming messages from a TCP byte stream. It allocates TCP-specific incoming objects, copies headers and data fragments out of TCP skbs, delivers completed RDS frames, handles congestion bitmap frames, and provides copy-to-user and free callbacks for TCP-backed incoming messages.

## Important APIs and Data Structures
- `struct rds_tcp_incoming` wraps `struct rds_incoming` and an skb queue.
- `rds_tcp_data_recv()` is the `tcp_read_sock()` descriptor callback that parses headers and data.
- `rds_tcp_recv_path()` drains a TCP socket in worker context.
- `rds_tcp_data_ready()` is the TCP socket data-ready callback.
- `rds_tcp_inc_copy_to_user()` copies queued skb data to a userspace iterator.
- `rds_tcp_recv_init()` and `rds_tcp_recv_exit()` manage the incoming slab cache.

## Control Flow
`rds_tcp_data_ready()` runs from TCP callback context, reads as much as possible with `GFP_ATOMIC`, and queues receive work if allocation fails. Worker context calls `rds_tcp_recv_path()`, locks the socket, and uses `GFP_KERNEL` for the same read path.

`rds_tcp_data_recv()` maintains partial-frame state in `t_tinc`, `t_tinc_hdr_rem`, and `t_tinc_data_rem`. It allocates a new incoming object when needed, copies header bytes until a full `struct rds_header` is available, then extracts payload slices with `pskb_extract()` into the incoming skb list. Once both header and data are complete, congestion bitmap frames update `conn->c_fcong`; other frames go to `rds_recv_incoming()`. The receive state is reset for the next frame and the incoming reference is dropped.

## Dependencies
The file depends on Linux TCP `tcp_read_sock()`, skb copy/extract helpers, RDS receive core, congestion-map helpers, RDS stats, and TCP connection state declared in `tcp.h`.

## Integration Points
`rds_tcp_transport.recv_path` points to `rds_tcp_recv_path()`, and `rds_tcp_transport.inc_copy_to_user`/`inc_free` point to the incoming callbacks here. `tcp.c` installs `rds_tcp_data_ready()` on connected sockets. `tcp_connect.c` calls `rds_tcp_recv_path()` during shutdown to drain already received data.

## Risks
TCP is a byte stream, so any bug in partial header/data accounting corrupts message boundaries. Allocation failure in callback context must fall back to worker context without losing data. Congestion bitmap frames must be exactly `RDS_CONG_MAP_BYTES`; corrupt lengths are ignored. The code assumes socket locking/callback locking around read paths is sufficient to protect `t_tinc` state.

## Test and Build Signals
Tests should include fragmented headers, fragmented payloads across multiple skbs, zero-length messages, congestion bitmap messages, allocation-failure retry paths, and shutdown drain behavior. Runtime counters for `copy_to_user` and successful `rds_recv_incoming()` delivery show receive integration.
