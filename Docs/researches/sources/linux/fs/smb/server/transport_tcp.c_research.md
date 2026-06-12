# Research: sources/linux/fs/smb/server/transport_tcp.c

## Purpose
Implements the TCP transport for KSMBD, including interface-bound listener sockets, accept threads, per-connection transport objects, socket read/write operations, and connection-limit enforcement.

## Important APIs/Data Structures
`struct interface` tracks a bound netdev, listener socket, listener kthread, and state. `struct tcp_transport` embeds `struct ksmbd_transport`, stores the accepted socket, and caches kvec arrays for reads. Exported APIs include `ksmbd_tcp_set_interfaces`, `ksmbd_find_netdev_name_iface_list`, `ksmbd_tcp_init`, and `ksmbd_tcp_destroy`.

## Control Flow
Startup registers a netdevice notifier. Configured interfaces create IPv6-or-IPv4 sockets, bind to device and port, listen, and run accept kthreads. Accepted sockets are rejected if global or per-IP limits are exceeded; otherwise they receive timeouts and spawn `ksmbd_conn_handler_loop`. Transport reads retry transient errors and writes call `kernel_sendmsg`.

## Dependencies
Depends on Linux socket APIs, kthreads, freezer hooks, netdevice notifiers, KSMBD connection allocation/list hashing, server configuration, and transport operation contracts.

## Integration Points
IPC startup calls `ksmbd_tcp_set_interfaces`; server startup calls `ksmbd_tcp_init`; connection handlers dispatch through the `ksmbd_tcp_transport_ops` read/write/disconnect/free callbacks.

## Risks
Listener lifecycle is tied to netdev up/down events and must avoid stale socket/thread pointers. Active connection accounting must decrement on allocation and disconnect failures. `kvec_array_init` assumes valid segment lengths and read progress.

## Test/Build Signals
Runtime tests should cover bind-all and explicit interface lists, IPv4 fallback, IPv6 dual-stack operation, netdev down/up transitions, max connection and max per-IP limits, read timeout/retry behavior, and clean shutdown.
