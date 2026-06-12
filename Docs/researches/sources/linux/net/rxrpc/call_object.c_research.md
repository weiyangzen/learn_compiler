# Research: sources/linux/net/rxrpc/call_object.c

## Purpose

`call_object.c` owns rxrpc call object allocation, publication, reference management, socket detachment, timer poking, client call setup, incoming call activation, cleanup, and call security query support.

## Important APIs and Data Structures

- `rxrpc_call_states[]` and `rxrpc_call_completions[]` provide trace/proc-readable labels.
- `rxrpc_call_jar` is the kmem cache for `struct rxrpc_call`.
- `rxrpc_poke_call()` queues a call on `local->call_attend_q` and wakes the I/O thread.
- `rxrpc_find_call_by_user_ID()` looks up a socket-owned call in the user-ID rbtree.
- `rxrpc_alloc_call()` initializes base call state, queues, timers, RTT and congestion defaults.
- `rxrpc_new_client_call()` creates and publishes a client call, then queues it for I/O-thread connection assignment.
- `rxrpc_incoming_call()` makes a preallocated service call live on a connection channel.
- `rxrpc_release_call()` and `rxrpc_release_calls_on_socket()` detach calls from sockets.
- `rxrpc_put_call()`, `rxrpc_cleanup_call()`, and `rxrpc_destroy_all_calls()` manage final lifetime and namespace teardown.
- Exported `rxrpc_kernel_query_call_security()` reports service ID, enctype, and security index.

## Control Flow

Client setup begins in `rxrpc_new_client_call()`. It obtains a global call limiter slot, allocates and initializes a call, locks the call's user mutex to shield partial setup, inserts the call into the socket user-ID rbtree and socket call list, adds it to the namespace call list, releases the socket lock, and queues it to `local->new_client_calls` through `rxrpc_connect_call()`. The I/O thread later assigns a bundle/channel and transitions it to `RXRPC_CALL_CLIENT_SEND_REQUEST`.

Service setup begins from a preallocated call. `rxrpc_incoming_call()` fills call ID, CID, service ID, and timestamp from the first DATA packet, marks the call exposed and `RXRPC_CALL_SERVER_RECV_REQUEST`, checks connection state, stores the call in the selected connection channel, adds peer error targeting, and starts the call timer.

Event scheduling is via `rxrpc_poke_call()`, which takes a call reference if it is not already on the local attend list, then wakes the I/O thread. The call timer uses this path. Release paths remove socket-visible state and user IDs, abort calls on socket shutdown, and drain receive queues. Final `rxrpc_put_call()` requires the call be complete, removes it from the namespace list, and runs cleanup either directly or from process-context work. Destruction frees Tx/Rx buffers, drops connection, bundle, peer, local, key, and pending txbuf references, then frees the call under RCU.

## Dependencies

The file depends on kernel timers, workqueues, slab caches, rbtrees, skbuff queues, refcounts, semaphores, RCU, socket locking, keys, tracepoints, RTT initialization, security initialization, client bundle lookup, connection disconnection, txbuf and skb cleanup, and recvmsg notification behavior.

## Integration Points

`sendmsg.c` and `af_rxrpc.c` create client calls through `rxrpc_new_client_call()`. `call_accept.c` uses `rxrpc_alloc_call()` and `rxrpc_incoming_call()` for service calls. `io_thread.c` processes calls queued by `rxrpc_poke_call()`. `conn_client.c` assigns client channels and disconnects client calls. `conn_object.c` stores final per-channel state on disconnect. `recvmsg.c` and socket release paths depend on the socket lists and release flags maintained here.

## Risks

Publishing a client call before connection assignment is intentional but risky; users can find it by ID while setup is incomplete, so `user_mutex` and completion-on-error paths must remain correct. Reference balancing spans socket user IDs, kernel callbacks, I/O-thread retention, connection channels, and attend queues. `rxrpc_release_call()` assumes exactly one release and BUGs on double release. Cleanup asserts both complete state and released flag, so prefail and error paths must set them consistently. Timer/work cancellation must avoid deadlock when cleanup is invoked from RCU or workqueue context.

## Test and Build Signals

Build signals include clean lockdep and refcount builds. Runtime signals include successful duplicate user-ID rejection, correct interruptible/uninterruptible call limiter behavior, client call creation failures surfacing through recvmsg when already attached, service calls appearing on the expected channel, socket close aborting and releasing all calls, no leaked calls in `rxrpc_destroy_all_calls()`, and valid values from `rxrpc_kernel_query_call_security()`.
