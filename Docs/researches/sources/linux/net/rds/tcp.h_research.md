# Research: sources/linux/net/rds/tcp.h

## Purpose
This header defines the private interface for the RDS TCP transport. It centralizes per-netns state, per-connection state, TCP statistics, constants, and cross-file function prototypes used by the RDS TCP implementation.

## Important APIs and Data Structures
- `RDS_TCP_PORT` defines the TCP listener port, `16385`.
- `struct rds_tcp_net` stores per-network namespace listener, accept-work, pending accepted socket, sysctl, and buffer-size state.
- `struct rds_tcp_incoming` wraps `struct rds_incoming` with an skb queue for data fragments received over TCP.
- `struct rds_tcp_connection` stores per-path TCP socket ownership, original callbacks, receive assembly state, work structs, info-export fields, client source-port group, and shutdown waitqueue.
- `struct rds_tcp_statistics` lists transport-specific counters.
- Prototypes connect the implementation files for TCP lifecycle, listen/accept, receive, send, and stats.

## Control Flow
The header itself has no runtime control flow. It defines the contracts that let `tcp.c` register the transport and let the RDS core call into `tcp_connect.c`, `tcp_send.c`, and `tcp_recv.c`. The prototypes also let socket callbacks installed in `tcp.c` dispatch to callback bodies in sibling files.

## Dependencies
The structures embed Linux socket, workqueue, waitqueue, ctl-table, skb, and list primitives through headers included by the corresponding `.c` files. The header assumes RDS core types such as `struct rds_conn_path`, `struct rds_connection`, `struct rds_incoming`, `struct rds_info_iterator`, and `struct rds_transport` are visible to includers.

## Integration Points
Every RDS TCP source in this work item includes this header. `struct rds_tcp_connection` is stored in `rds_conn_path.cp_transport_data`, making it the bridge between core RDS path state and TCP socket state. `DECLARE_PER_CPU(rds_tcp_stats)` and `rds_tcp_stats_inc()` integrate TCP counters with the global RDS stats export.

## Risks
Because this header exposes shared private state, field changes require coordinated updates across all TCP transport files. Callback pointer fields are typed as `void *`, so misuse may escape compile-time checking. Receive state fields must remain consistent with `tcp_recv.c`; path/socket fields must remain consistent with connect, accept, reset, and shutdown paths.

## Test and Build Signals
Compile success across all RDS TCP files is the primary signal. Runtime validation should show path-specific `cp_transport_data` allocation for each multipath worker, TCP stats increments through `rds_tcp_stats_inc()`, and stable callback install/restore behavior.
