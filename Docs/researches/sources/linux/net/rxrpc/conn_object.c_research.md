# Research: sources/linux/net/rxrpc/conn_object.c

## Purpose

`conn_object.c` provides common rxrpc connection object allocation, lookup, event poking, call disconnection, reference management, service connection reaping, destruction, and namespace-wide connection teardown.

## Important APIs and Data Structures

- Tunables `rxrpc_connection_expiry` and `rxrpc_closed_conn_expiry` define service connection idle lifetime.
- `rxrpc_poke_conn()` queues a connection on `local->conn_attend_q` and wakes the I/O thread.
- `rxrpc_alloc_connection()` initializes a generic connection object.
- `rxrpc_find_client_connection_rcu()` looks up client connections by local IDR ID and validates epoch/local/peer port.
- `__rxrpc_disconnect_call()` caches final call result in a channel and clears the active call pointer.
- `rxrpc_disconnect_call()` handles common call disconnection for client and service calls.
- `rxrpc_queue_conn()` queues the workqueue connection processor.
- `rxrpc_get_connection()`, `rxrpc_get_connection_maybe()`, and `rxrpc_put_connection()` manage connection refs.
- `rxrpc_service_connection_reaper()` expires idle service connections.
- `rxrpc_destroy_all_connections()` forces namespace teardown and checks leaks.

## Control Flow

Connections are allocated zeroed, with timers, work items, queues, locks, default no-security module, debug ID, and idle timestamp initialized. Client connections are later inserted into `local->conn_ids` by `conn_client.c`; service connections are placed on namespace lists by `conn_service.c`.

When a call completes, `rxrpc_disconnect_call()` marks the call disconnected, updates the peer slow-start threshold, removes the call from peer error targets, and dispatches to client-specific disconnect or service disconnect. For service calls it records final ACK/ABORT state with `__rxrpc_disconnect_call()`, updates idle timestamp, decrements active count, and arms the service reap timer if the connection becomes idle.

Connection refs are dropped through `rxrpc_put_connection()`. Final cleanup cancels timers/work, removes proc list entries, marks PMTUD probe loss if needed, purges queues, frees queued response skb, performs client-specific ID cleanup, clears security, drops key/bundle/peer/local refs, drains page-frag cache, and frees the object under RCU.

The service reaper scans `rxnet->service_conns`, skips active and preallocated connections, applies normal or closed-service expiry, atomically marks dead connections with active `-1`, unpublishes service connections, moves them to a graveyard, and drops their list refs outside the lock. Namespace teardown schedules the reaper, verifies no service/proc list leaks, and waits for `nr_conns` to reach zero.

## Dependencies

The file depends on timers, workqueues, RCU, refcounts, IDR lookup, namespace connection locks, peer/local refs, security clear callbacks, skb/tx response cleanup, page-frag cache draining, PMTUD state, and client/service helper files.

## Integration Points

`io_thread.c` uses client connection lookup and connection poking. `conn_client.c` allocates client connections, disconnects client calls, and receives cleanup callbacks. `conn_service.c` preallocates/publishes/unpublishes service connections. `call_event.c` calls `rxrpc_disconnect_call()` on completed calls. `conn_event.c` is queued through `rxrpc_queue_conn()` and timers.

## Risks

Connection lifetime spans RCU lookup, IDR entries, service rbtrees, namespace lists, connection work, timers, active channel calls, idle cache refs, and proc lists. Destroying while `processor` work or timers can rearm requires careful cancellation and sometimes process-context destruction. `__rxrpc_disconnect_call()` caches terminal state used after the call is freed; wrong `last_type` or `last_call` corrupts retransmission behavior. Service reaping must not reap preallocated or active connections and must atomically transition active from zero to `-1`.

## Test and Build Signals

Signals include successful client lookup by incoming ACK/response packets, correct service idle reaping, no leaked connections in namespace teardown, no PMTUD probe left marked active after connection destruction, correct cached final ACK/ABORT retransmission, and clean lockdep/refcount output under concurrent packet input and socket close. Tests should vary `rxrpc_connection_expiry` and closed-service expiry.
