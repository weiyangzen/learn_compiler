# Research: sources/linux/net/rxrpc/conn_service.c

## Purpose

`conn_service.c` manages service-side connection indexing. It preallocates service connection records, initializes new incoming service connections, publishes them in a per-peer rbtree for packet demux, looks them up under RCU/seqlock rules, and unpublishes them before destruction.

## Important APIs and Data Structures

- `rxrpc_find_service_conn_rcu()` finds a service connection by `{epoch, cid}` under a peer.
- `rxrpc_prealloc_service_connection()` allocates a service connection and places it on namespace service/proc lists before it is used.
- `rxrpc_new_incoming_connection()` fills protocol/security/service fields for a new service connection and publishes it.
- `rxrpc_unpublish_service_conn()` removes a service connection from `peer->service_conns`.
- Internal `rxrpc_publish_service_conn()` inserts or replaces a connection in the peer rbtree.
- Important structures are `struct rxrpc_peer`, `struct rxrpc_connection`, `struct rxrpc_conn_proto`, `struct rxrpc_sock`, and `struct rxrpc_skb_priv`.

## Control Flow

Service connection objects are preallocated by `rxrpc_prealloc_service_connection()`, which sets state `RXRPC_CONN_SERVICE_PREALLOC`, gives the object two refs, increments namespace connection count, and adds it to `rxnet->service_conns` and `conn_proc_list`. This avoids list insertion from the packet receive critical path.

On the first packet for a new service connection, `rxrpc_new_incoming_connection()` copies epoch, masked CID, service ID, security index, selected security module, client/server direction, and optional service-upgrade result from the packet and socket. It sets state to `RXRPC_CONN_SERVICE_UNSECURED` if security is required or `RXRPC_CONN_SERVICE` otherwise, sets active count to one, and calls `rxrpc_publish_service_conn()`.

Packet demux uses `rxrpc_find_service_conn_rcu()`. Because rbtree walking is not reliable under only RCU while mutations can happen, the function uses `read_seqbegin_or_lock()` on `peer->service_conn_lock`, retries on sequence changes, and returns a matching connection without taking a ref. Callers then use `rxrpc_get_connection_maybe()`.

Unpublishing takes the write seqlock and erases the rbnode if `RXRPC_CONN_IN_SERVICE_CONNS` was set.

## Dependencies

The file depends on rbtrees with RCU node operations, seqlocks, namespace connection locks, service connection reaping from `conn_object.c`, connection allocation from `conn_object.c`, incoming call allocation from `call_accept.c`, security lookup from `security.c`, and peer lookup from peer object code.

## Integration Points

`call_accept.c` consumes preallocated service connections and initializes them here. `io_thread.c` looks up existing service connections before deciding to allocate a new incoming call. `conn_object.c` reaps and unpublishes idle service connections. Proc listing uses the namespace lists populated during preallocation.

## Risks

The service rbtree is attacker-influenced through client-chosen epoch and CID, so the per-peer rbtree and seqlock design is intentional. Incorrect lock/RCU use can return stale or freed connections. Publishing duplicate live connections is treated as a BUG because incoming connection setup should be non-reentrant for a given packet path. Replacing a zero-ref old connection must clear its published flag. Service upgrade changes `service_id` for all subsequent calls on the connection, so first-packet handling must be exact.

## Test and Build Signals

Signals include successful demux of repeated service packets to the same connection, creation of new service connections for new `{epoch,cid}` pairs, secured and unsecured state initialization, service upgrade from configured source to target service ID, clean unpublish on reaping, and no lookup crashes under packet churn with RCU and lockdep enabled.
