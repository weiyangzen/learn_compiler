# Research: sources/linux/net/rxrpc/af_rxrpc.c

## Purpose
This file implements the AF_RXRPC socket-family entry point and module lifecycle. It validates/binds/connects RxRPC socket addresses, creates sockets, handles listen/send/poll/shutdown/release operations, exposes kernel-service helper APIs, registers protocol operations, and initializes global RxRPC infrastructure.

## Important APIs and Data Structures
- `rxrpc_rpc_ops` is the `proto_ops` table for PF_RXRPC sockets.
- `rxrpc_proto` describes the kernel socket object type and embeds `struct rxrpc_sock`.
- `rxrpc_family_ops` registers PF_RXRPC creation.
- `rxrpc_validate_address()`, `rxrpc_bind()`, `rxrpc_connect()`, `rxrpc_listen()`, `rxrpc_sendmsg()`, `rxrpc_setsockopt()`, `rxrpc_getsockopt()`, `rxrpc_poll()`, `rxrpc_shutdown()`, and `rxrpc_release()` implement the user-facing socket API.
- Exported kernel APIs include peer lookup/refcount helpers, `rxrpc_kernel_begin_call()`, call shutdown/put/life checks, and notification setup.
- Module globals include `rxrpc_debug`, `rxrpc_debug_id`, `rxrpc_n_rx_skbs`, and `rxrpc_workqueue`.

## Control Flow
Socket creation validates that the requested transport protocol is IPv4 or configured IPv6 and that the socket type is datagram. It allocates a PF_RXRPC sock, initializes queues, locks, call trees, state, write-space callback, and network keepalive timer.

Bind validates a `sockaddr_rxrpc`, looks up a local UDP endpoint, and either binds as a client endpoint or registers a server service on the local object. A second server service can be bound in a constrained `SERVER_BOUND2` flow. Listen validates backlog, preallocates service call resources, and transitions server sockets to listening or disabled states.

Send auto-binds unbound client sockets to a local endpoint, applies a connected destination if one was configured, then dispatches to normal or out-of-band send helpers. Setsockopt handles exclusive connections, security keys/keyrings, minimum security level, service upgrade pairing, and manage-response mode, mostly before the socket is bound. Release marks the socket closed, detaches service ownership, discards preallocation, releases calls, flushes work, purges queues, drops local/key references, and releases the socket reference.

Module init builds the call slab, ordered high-priority workqueue, security subsystem, pernet operations, protocol, socket family, key types, and sysctls. Exit unregisters those in reverse order, waits for RCU cleanup, destroys workqueue/security state, and frees the call slab.

## Dependencies
The file depends on Linux socket, key, workqueue, proc, poll, and namespace APIs. It calls many RxRPC internal helpers declared in `ar-internal.h`, including local/peer lookup, call creation, service preallocation, security/key setup, sendmsg/recvmsg helpers, queue purging, net namespace operations, and sysctl lifecycle.

## Integration Points
The kernel socket layer reaches this file through `sock_register(PF_RXRPC)` and `proto_register()`. Userspace uses PF_RXRPC sockets with `SOL_RXRPC` options. Kernel users such as filesystem clients can call the exported peer and call APIs. Kconfig/Makefile optional objects supply security, sysctl, proc, and IPv6 functionality used here.

## Risks
Socket state transitions are strict; options that must be set before binding return `-EISCONN` afterward. Address validation must zero unused sockaddr tail bytes and enforce transport family/length compatibility. Service sockets own `local->service`, so release must clear it under the local services lock. `rxrpc_kernel_begin_call()` assumes the supplied peer belongs to the socket's local endpoint and warns/fails otherwise. Init error unwinding must mirror successful registration order to avoid leaked key types, protocol registrations, or workqueue/slab resources.

## Test and Build Signals
Build signals include PF_RXRPC protocol registration, optional IPv6 compilation, key type registration, and sysctl stubs or implementation depending on config. Runtime tests should cover socket creation, bind/listen, client auto-bind send, connected send, sockopts before and after bind, poll readability/writability, shutdown/release cleanup, kernel call helper use, and module unload with `rxrpc_n_rx_skbs` returning to zero.
