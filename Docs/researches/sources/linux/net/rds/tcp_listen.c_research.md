# Research: sources/linux/net/rds/tcp_listen.c

## Purpose
This file implements the passive listen and accept side of RDS-over-TCP. It creates listener sockets, handles listen-socket readiness callbacks, accepts child sockets, maps them onto RDS connection paths, resolves address-order races, and supports multipath slot selection.

## Important APIs and Data Structures
- `rds_tcp_keepalive()` applies TCP keepalive settings used by both active and accepted sockets.
- `rds_tcp_accept_one()` accepts one pending TCP child socket and attaches it to an RDS path or stores it for later when no slot is available.
- `rds_tcp_accept_one_path()` chooses an available connection path, using source-port modulo encoding when negotiated.
- `rds_tcp_conn_slots_available()` schedules accept work when a path slot frees up.
- `rds_tcp_listen_data_ready()` is the listener `sk_data_ready` callback.
- `rds_tcp_listen_init()` and `rds_tcp_listen_stop()` create and destroy listener sockets.

## Control Flow
Listener initialization creates a kernel TCP socket, enables reuse and nodelay, saves the default `sk_data_ready` in `sk_user_data`, installs `rds_tcp_listen_data_ready()`, binds to wildcard address on `RDS_TCP_PORT`, and listens with backlog 64.

When the listener reports data readiness, the callback queues accept work if the socket is still listening, then calls the saved default readiness handler. Accept work calls `rds_tcp_accept_one()` until no more sockets are ready. Each accepted socket is keepalive-tuned, address-normalized, checked to reject local-address connections except loopback, and mapped to an RDS connection. If the peer address is smaller, the socket can become the accepted side of the connection; otherwise the socket is reset and the larger-address peer is forced toward active reconnect. Successful attachment installs callbacks, marks the path up, queues receive work, and may send a probe ping when multipath count is unknown.

## Dependencies
The file depends on Linux TCP, IPv4/IPv6 socket address state, RDS connection creation, path state transitions, TCP callback helpers from `tcp.c`, active connect triggering from RDS core, and `rds_send_ping()` from `send.c`.

## Integration Points
Per-netns setup in `tcp.c` calls `rds_tcp_listen_init()` and initializes accept work. `rds_tcp_listen_data_ready()` feeds `rds_tcp_accept_work()`. `rds_tcp_conn_slots_available()` is registered as the transport slot-availability callback so previously stashed accepted sockets can be retried.

## Risks
Accepted sockets may already contain acknowledged RDS data before a path slot is free; the code preserves one accepted socket in `rds_tcp_accepted_sock` rather than dropping it. Callback installation happens late, so the file explicitly checks for close states after installing callbacks. Multipath source-port modulo logic can reject or drop the wrong lane if negotiation state is inconsistent. Teardown must serialize listener callback restoration with accept work flushing.

## Test and Build Signals
Runtime signals include a listening TCP socket on `RDS_TCP_PORT`, accepted connections from smaller-address peers, rejected/reset larger-address passive attempts, successful stashing and retry on `-ENOBUFS`, and receive work queued after accept. Multipath tests should verify source-port-to-path mapping.
