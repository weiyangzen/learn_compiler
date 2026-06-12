# Research: sources/linux/net/rds/tcp_connect.c

## Purpose
This file handles active RDS-over-TCP connection establishment, TCP state-change callbacks, and path shutdown. It translates TCP socket state into RDS path state and implements the active side of the smaller-address-to-larger-address connection policy.

## Important APIs and Data Structures
- `rds_tcp_state_change()` is installed as `sk_state_change` and reacts to `TCP_ESTABLISHED`, close states, and shutdown-related TCP states.
- `rds_tcp_conn_path_connect()` creates, tunes, binds, callback-installs, and nonblocking-connects a kernel TCP socket for an RDS path.
- `rds_tcp_conn_path_shutdown()` shuts down the TCP socket, drains receive data, drops acknowledged sends, restores callbacks, and releases the socket.
- `struct rds_tcp_connection` supplies `t_conn_path_lock`, `t_sock`, receive waitqueue, and tracking fields.

## Control Flow
On TCP state changes, the callback reads `sk_user_data` to find the RDS path, calls the original TCP callback after RDS handling, and maps established sockets to `rds_connect_path_complete()` unless address ordering requires dropping the path to force the peer to reconnect. Close-related states wake shutdown waiters and drop the RDS path.

Active connect skips nonzero multipath lanes until negotiation has learned multiple paths. It creates either IPv4 or IPv6 kernel TCP sockets based on the RDS local address, applies TCP tuning, binds a local source port whose low bits encode `cp_index`, installs callbacks before `kernel_connect()`, and accepts `-EINPROGRESS` as success. On failure it restores callbacks and releases the socket.

Shutdown sends `SHUT_WR`, repeatedly calls `rds_tcp_recv_path()` while waiting for TCP to reach closing states and for the receive queue to empty, then locks the socket, records `snd_una`, drops ACKed RDS messages with `rds_send_path_drop_acked()`, restores callbacks, releases the socket, and resets any partial incoming frame.

## Dependencies
The file depends on Linux TCP socket helpers, RDS connection state helpers, send ACK dropping in `send.c`, receive draining in `tcp_recv.c`, callback helpers in `tcp.c`, and keepalive setup in `tcp_listen.c`.

## Integration Points
`rds_tcp_transport.conn_path_connect` and `.conn_path_shutdown` point to this file. TCP calls `rds_tcp_state_change()` after callbacks are installed. RDS worker logic in `threads.c` invokes active connect and shutdown through transport callbacks.

## Risks
The active connect path installs callbacks before nonblocking connect, so callback races are expected and must be synchronized by `t_conn_path_lock` and socket callback locks. Source-port group selection can fail under port exhaustion. Shutdown waits up to roughly five seconds for TCP/receive drain; after timeout, comments acknowledge theoretical message loss. Address ordering policy is crucial to resolving dueling connects.

## Test and Build Signals
Useful tests include active IPv4 and IPv6 connects, multipath lane connects after negotiation, dueling SYN scenarios, reconnect after TCP reset, and teardown with pending receive data. Runtime stats such as TCP socket info `last_seen_una` and successful ACK dropping during shutdown indicate integration is working.
