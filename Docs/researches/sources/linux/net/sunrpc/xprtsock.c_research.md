# Research: sources/linux/net/sunrpc/xprtsock.c

## Purpose
`xprtsock.c` implements the SUNRPC socket transport classes for AF_LOCAL, UDP, TCP, TCP-with-TLS, and the NFS backchannel TCP transport. It creates and registers `rpc_xprt` classes, owns socket setup and teardown, sends RPC requests, receives replies, handles reconnects, reports socket errors, and exposes SUNRPC socket tunables.

## Important APIs/Data Structures
The file centers on `struct sock_xprt` containers around `struct rpc_xprt`, although that type is declared outside this file. Important local objects are the `xs_*_ops` `rpc_xprt_ops` tables, `xs_*_transport` `xprt_class` registrations, `xs_tunables_table`, and module parameters for reserved source ports and TCP/UDP slot table sizes. Notable functions include `xs_setup_xprt()`, `xs_setup_local()`, `xs_setup_udp()`, `xs_setup_tcp()`, `xs_setup_tcp_tls()`, `xs_setup_bc_tcp()`, `xs_connect()`, `xs_close()`, `xs_tcp_shutdown()`, and `init_socket_xprt()`/`cleanup_socket_xprt()`.

## Control Flow
Initialization registers a `/proc/sys/sunrpc` table and all transport classes. A caller creates a transport through the class-specific setup function, which allocates an `rpc_xprt`, copies destination/source addresses, sets protocol, timeouts, ops, address strings, and work items. Connect paths schedule protocol-specific delayed work to create sockets, bind source ports, connect, install callbacks, set buffer/timeouts, and mark the RPC transport connected. Send paths use local, UDP, or stream framing helpers; stream transports prepare RPC record fragments before send. Receive callbacks schedule work that drains datagrams or stream fragments, matches replies by XID, and wakes RPC tasks. Error and state-change callbacks close/reset transport state and trigger reconnect handling.

## Dependencies
The implementation depends on Linux sockets, TCP/UDP/IP/IPv6, UNIX sockets, kernel workqueues, sysctl, SUNRPC client transport APIs, rpcbind, optional TLS handshake support, memory reclaim hooks, and optional SUNRPC backchannel support.

## Integration Points
The exported integration points are `init_socket_xprt()` and `cleanup_socket_xprt()` for SUNRPC module lifecycle. Registered `xprt_class` objects make the transports visible to the RPC client core. The ops tables plug into reservation, slot allocation, rpcbind, request send, reply wait, close, destroy, stats, swap, disconnect injection, TCP connect timeout, and backchannel hooks.

## Risks
Socket callback replacement and restoration are high-risk lifetime areas because callbacks run concurrently with close and destroy. Stream receive paths must preserve RPC record marker parsing and partial-fragment state. Reserved-port selection, autobind, reconnect timeout backoff, and TLS handshake status all affect mount reliability. The backchannel setup reuses an existing service socket and must not treat it like a normal actively connected client socket.

## Test/Build Signals
Build signals include SUNRPC socket transport compilation with IPv4/IPv6, sysctl, TLS, and backchannel combinations. Runtime signals include successful NFS mounts over UDP/TCP/local transports, rpcbind port discovery, reply matching, reconnect after server restart, `/proc/sys/sunrpc` tunables, transport stats, TLS handshake success/failure handling, and NFSv4.1 callback traffic.
