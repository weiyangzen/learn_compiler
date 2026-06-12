# Research: sources/linux/net/tipc/topsrv.c

## Purpose

`topsrv.c` implements the TIPC topology server. It accepts topology subscription clients over a kernel AF_TIPC listener, manages per-client subscription lists, queues topology events to clients, and supports in-kernel subscribers by delivering events back into the local TIPC socket receive path.

## Important APIs/Data Structures

- `struct tipc_topsrv` owns the connection idr, idr lock/count, network namespace, accept work, receive/send ordered workqueues, listener socket, and server name.
- `struct tipc_conn` owns a connection reference count, connection id, optional socket, connected flag, server pointer, subscription list and lock, receive work, outbound event queue and lock, and send work.
- `struct outqueue_entry` stores a pending `struct tipc_event` plus an inactive flag used for timeout-triggered cleanup.
- Public APIs are `tipc_topsrv_queue_evt()`, `tipc_topsrv_kern_subscr()`, `tipc_topsrv_kern_unsubscr()`, `tipc_topsrv_init_net()`, and `tipc_topsrv_exit_net()`.
- Internal helpers allocate, lookup, close, and reference connections; receive subscription records; send queued events; create the listener; and start/stop workqueues.

## Control Flow

Per-net initialization calls `tipc_topsrv_start()`, which allocates the server, initializes the idr and subscription counter, creates ordered receive and send workqueues, creates a kernel SEQPACKET AF_TIPC listener, sets its importance to critical, binds it to `TIPC_TOP_SRV` at node scope, and starts listening.

When the listener has data, `tipc_topsrv_listener_data_ready()` queues accept work. `tipc_topsrv_accept()` accepts new sockets, allocates `struct tipc_conn`, stores it in the idr, attaches socket callbacks, and triggers receive processing. Receive work reads fixed-size `struct tipc_subscr` records with `sock_recvmsg()`. A cancel filter deletes matching subscriptions; otherwise the server enforces `TIPC_MAX_SUBSCR`, creates a subscription through `tipc_sub_subscribe()`, increments namespace accounting, and links it to the connection.

Publication and timeout events arrive through `tipc_topsrv_queue_evt()`. It looks up the connection, copies the event into an outbound queue entry, and queues send work. Send work writes events to the client socket with `kernel_sendmsg()` or, for kernel subscribers with no socket, calls `tipc_topsrv_kern_evt()` to build a local TIPC message and feed it through `tipc_sk_rcv()`.

Shutdown closes each connection, deletes subscriptions, restores module references for the listener socket, stops workqueues, releases the listener, destroys the idr, and frees the server.

## Dependencies

- `subscr.h` supplies subscription APIs and constants.
- `socket.h` supplies AF_TIPC socket helpers for listener setup and local kernel event delivery.
- `core.h`, `addr.h`, `msg.h`, and `bearer.h` supply namespace, address, message, and TIPC topology constants.
- Kernel dependencies include sockets, idr, kref, workqueues, spinlocks, module reference accounting, and socket callbacks.

## Integration Points

- `subscr.c` queues topology events to `tipc_topsrv_queue_evt()`.
- Name-table subscription creation and deletion are reached indirectly through `tipc_sub_subscribe()` and `tipc_sub_unsubscribe()`.
- Kernel users call `tipc_topsrv_kern_subscr()` and `tipc_topsrv_kern_unsubscr()` to receive topology events on a local TIPC port.
- The listener uses the socket-layer helpers from `socket.c` and the standard kernel socket API.

## Risks

- Connection lifetime spans socket callbacks and workqueues; kref ownership must match queued work and idr references.
- `tipc_conn_lookup()` and close paths are sensitive to connected-flag races with callbacks.
- Event queue entries are allocated in atomic context and can be dropped on memory pressure.
- Timeout events mark entries inactive and cause subscription deletion during send; this cross-couples send progress with cleanup.
- Listener module reference adjustments are unusual and must remain paired during start and stop.

## Test/Build Signals

- Build coverage requires AF_TIPC socket support and subscription/name-table integration.
- Runtime signals include successful creation of the topology server per net namespace, accepting topology clients, processing subscription and cancellation records, enforcing `TIPC_MAX_SUBSCR`, delivering publication and timeout events, and clean namespace teardown.
- Kernel subscription tests should confirm that events are injected through `tipc_sk_rcv()` and received by the requested local port.
