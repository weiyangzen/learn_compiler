# Research: sources/linux/net/rds/tcp.c

## Purpose
This file is the main RDS-over-TCP transport module. It registers the `rds_tcp_transport`, allocates per-path TCP transport state, installs socket callbacks, manages per-network namespace listeners and sysctls, exports TCP socket info, and tears down all TCP-backed RDS connections on module or namespace exit.

## Important APIs and Data Structures
- `struct rds_transport rds_tcp_transport` binds RDS core callbacks to TCP implementations for connect, shutdown, send, receive, stats, and local-address validation.
- `struct rds_tcp_connection` instances are allocated per RDS path by `rds_tcp_conn_alloc()` and stored in `cp_transport_data`.
- `struct rds_tcp_net` is per-netns state for the listener, accept work, pending accepted socket, sysctl table, and socket buffer sizes.
- `rds_tcp_set_callbacks()`, `rds_tcp_restore_callbacks()`, and `rds_tcp_reset_callbacks()` replace and restore TCP socket callbacks.
- `rds_tcp_init()` and `rds_tcp_exit()` register the transport, pernet operations, info providers, receive slab, and connection slab.

## Control Flow
Module init creates the TCP connection slab, initializes receive support, registers pernet state, registers the RDS transport, and adds info providers. Per-network init creates or duplicates the sysctl table, registers `net/rds/tcp`, creates an IPv6 listener when possible, falls back to IPv4 if needed, and initializes accept work.

Connection allocation creates one `struct rds_tcp_connection` per `RDS_MPATH_WORKERS` path, initializes locks and receive state, attaches each to its path, and then links all objects into a global list. Callback installation records original TCP callbacks, assigns RDS `data_ready`, `write_space`, and `state_change` callbacks, tracks the socket in the info list, and updates IPv4/IPv6 counts. Reset handles dueling SYN cases by forcing a non-UP path state, waiting for transmit to quiesce, cancelling send/receive work, restoring the old socket, resetting RDS send state, and installing callbacks on the replacement socket.

Sysctl writes to TCP send or receive buffer sizes call `rds_tcp_sysctl_reset()`, which drops existing paths in that netns so reconnects use the new buffer sizing.

## Dependencies
This file depends on Linux TCP socket APIs, pernet infrastructure, sysctl APIs, address validation helpers, and RDS core connection/path/info APIs. It calls functions implemented in sibling TCP files: connect/shutdown in `tcp_connect.c`, listen/accept in `tcp_listen.c`, receive in `tcp_recv.c`, send in `tcp_send.c`, and stats in `tcp_stats.c`.

## Integration Points
RDS core discovers TCP through `rds_trans_register()`. The RDS info interface uses `rds_tcp_tc_info()` and `rds6_tcp_tc_info()` to expose live TCP socket state. Net namespace lifecycle drives listener creation and teardown. TCP socket callbacks feed RDS worker queues and ACK processing through the functions installed here.

## Risks
Socket callback ownership is the central risk. `t_sock`, callback pointers, info lists, and path state must be updated under the right callback and transport locks to avoid use-after-free or callbacks firing on partially detached state. Namespace teardown has to preserve accepted-but-not-yet-attached sockets and destroy each logical RDS connection only once despite multiple path objects. Sysctl-triggered reconnects can interrupt active flows.

## Test and Build Signals
Build coverage needs `CONFIG_RDS_TCP`-style transport compilation with IPv4 and optional IPv6. Runtime signals include successful registration messages, listener creation on port `RDS_TCP_PORT`, `RDS_INFO_TCP_SOCKETS` and `RDS6_INFO_TCP_SOCKETS` output, working sysctl entries under `net/rds/tcp`, and clean module/netns teardown without leaked connection objects.
