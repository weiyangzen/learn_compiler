# Research: sources/linux/include/linux/net.h

## Purpose
This is the central kernel header for socket-layer networking interfaces. It defines socket types, socket state containers, protocol operation tables, network protocol family registration, kernel socket helpers, rate-limited network logging, and sendpage safety checks.

## Important APIs/Data Structures
- `sockopt_t` wraps socket option input/output `iov_iter` state plus an option length.
- `enum socket_flags`, `enum sock_type`, socket creation flags, and `enum sock_shutdown_cmd` define socket behavior.
- `struct socket_wq` contains socket wait queue, async notification state, flags, and RCU cleanup.
- `struct socket` is the BSD socket object with state, type, flags, file backpointer, protocol `sock`, operation table, and wait queue.
- `struct proto_ops` is the per-protocol socket method table for bind, connect, accept, poll, ioctl, timestamp, listen, shutdown, sockopts, send/recv, mmap, splice, and locked internal operations.
- `struct net_proto_family` registers protocol-family socket creation.
- Public helpers include `sock_register()`, `sock_create*()`, `sock_alloc()`, `sock_release()`, `sock_sendmsg()`, `sock_recvmsg()`, `sock_alloc_file()`, `sockfd_lookup()`, and kernel `bind/listen/accept/connect` wrappers.

## Control Flow
Socket creation enters through `sock_create*()` or `__sock_create()`, finds a registered `net_proto_family`, and calls its `create()` operation to populate a `struct socket`. Later operations dispatch through `socket->ops`. Kernel callers can use `kernel_sendmsg()`/`kernel_recvmsg()` and other wrappers instead of syscall paths. Logging macros gate messages through `net_ratelimit()`.

## Dependencies
The header depends on stringification, randomness, wait queues, fcntl flags, RCU, one-time initialization, filesystem, memory management, sockptr, UIO, and UAPI network definitions. It references many networking and VFS structures by forward declaration.

## Integration Points
This is the socket API boundary between protocol implementations, the VFS file layer, syscall code, and in-kernel socket users. Module alias macros integrate protocol modules with module autoloading.

## Risks
Protocol operation callbacks have strict calling conventions; for example, `recvmsg` must update `msg_namelen` only when `msg_name` is present. `sendpage_ok()` rejects slab or uncounted pages to prevent page lifetime bugs. Incorrect socket flag handling can break async wakeups or nonblocking/close-on-exec behavior.

## Test/Build Signals
Build signals are broad networking compilation. Runtime tests include socket creation for registered/unregistered families, send/recv paths, sockopt iterator behavior, poll/async wakeups, kernel socket wrappers, rate-limited logging, and sendpage rejection for invalid page types.
