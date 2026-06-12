# Research: sources/linux/net/rxrpc/call_accept.c

## Purpose

`call_accept.c` handles service-side incoming call preparation and acceptance. It maintains a preallocated backlog of peers, service connections, and calls so the I/O path can instantiate incoming DATA call 1 packets without sleeping or doing heavy allocation, then publishes new service calls to the socket and connection machinery.

## Important APIs and Data Structures

- `rxrpc_service_prealloc()` allocates the `struct rxrpc_backlog` container for a service socket.
- `rxrpc_user_charge_accept()` and exported `rxrpc_kernel_charge_accept()` add one preallocated call, connection, and peer slot and attach a user call ID.
- `rxrpc_discard_prealloc()` drains unused backlog peers, connections, and calls on service shutdown.
- `rxrpc_new_incoming_call()` validates an incoming packet against the listening service, allocates from the backlog, publishes the call, and queues the first packet to the call.
- Internal `rxrpc_service_prealloc_one()` builds one backlog entry and registers its `struct rxrpc_call` in the socket user-ID rbtree.
- Internal `rxrpc_alloc_incoming_call()` consumes backlog rings and either creates a new service connection/peer or attaches to an existing connection.
- Core structures are `struct rxrpc_sock`, `struct rxrpc_backlog`, `struct rxrpc_call`, `struct rxrpc_connection`, `struct rxrpc_peer`, and `struct rxrpc_skb_priv`.

## Control Flow

Userspace or a kernel service first calls a charge-accept path. `rxrpc_service_prealloc_one()` checks `sk_ack_backlog` limits, ensures the backlog has enough peers and connections for the number of call slots, allocates a service call, marks it `RXRPC_CALL_SERVER_PREALLOC`, sets the initial-ping event, and inserts it into the socket's `rx->calls` rbtree and `rx->sock_calls` list with the supplied user ID.

When the I/O thread sees a first service DATA packet without an existing call, `rxrpc_new_incoming_call()` checks that it is a DATA packet, finds the listening socket under `local->services_lock`, verifies the service ID and security, rejects disabled or closing services, and calls `rxrpc_alloc_incoming_call()`. That helper consumes a preallocated peer and connection if necessary, publishes the service connection, consumes a call slot, fills call references and security fields, and returns the call.

`rxrpc_new_incoming_call()` then calls `rxrpc_incoming_call()` to make the call live on the connection channel, notifies kernel service callbacks when present, queues a connection challenge if the service connection is unsecured, adds the call to peer error targets, queues the first packet to the call rx queue, and drops the input reference. Unsupported services/security and closed services mark the skb for direct rejection or discard.

## Dependencies

The file depends on Linux socket state, circular-buffer helpers, rbtrees, spinlocks/rwlocks, RCU list publication, skb metadata, and rxrpc allocation/refcount helpers from peer, connection, call, security, output rejection, and MTU modules. It calls into `rxrpc_get_incoming_security()`, `rxrpc_new_incoming_connection()`, `rxrpc_incoming_call()`, `rxrpc_queue_conn()`, `rxrpc_assess_MTU_size()`, and `rxrpc_queue_rx_call_packet()`.

## Integration Points

This is the bridge from service listen backlog management to the packet demux path in `io_thread.c`. It is also the provider behind `rxrpc_kernel_charge_accept()` used by in-kernel services, and it interacts with socket callbacks `user_attach_call`, `notify_new_call`, and `discard_new_call`. The service connection objects it consumes are later managed by `conn_service.c` and reaped by `conn_object.c`.

## Risks

The backlog invariant `calls <= conns <= peers` is critical; breaking it can leave incoming packets without preallocated objects in the I/O path. User call IDs must remain unique in `rx->calls`, including races between charging threads. Shutdown races are sensitive: `incoming_lock` protects service shutdown against in-progress incoming call creation, and `rxrpc_discard_prealloc()` must not free objects while the I/O path can consume them. Incorrect error marking can send the wrong reject type on the wire. Kernel service callbacks hold references and must be paired with the right puts on discard.

## Test and Build Signals

Useful build signals are successful AF_RXRPC builds with kernel service support and lockdep enabled. Runtime signals include successful `listen()`/accept precharging, `-ENOBUFS` when socket accept backlog is full, `-EBADSLT` on duplicate user call IDs, correct BUSY or ABORT rejects when backlog or service state prevents acceptance, and no refcount leaks after closing a listening socket with unused preallocations. Service tests should cover unsecured and secured incoming connections, second-service IDs, and service-upgrade configuration.
