# Research: sources/linux/net/rxrpc/conn_client.c

## Purpose

`conn_client.c` manages client-side connection bundles, connection allocation, channel assignment, connection reuse, idle caching, service-upgrade probing, and client connection cleanup.

## Important APIs and Data Structures

- Tunables `rxrpc_reap_client_connections`, `rxrpc_conn_idle_client_expiry`, and `rxrpc_conn_idle_client_fast_expiry` control idle connection reaping.
- `struct rxrpc_bundle` groups reusable client connections for a peer/key/security/service tuple.
- `rxrpc_look_up_bundle()` finds or creates a bundle for a client call.
- `rxrpc_connect_client_calls()` moves new client calls into bundle wait queues and assigns channels.
- `rxrpc_expose_client_call()` marks a call ID as used on the wire and adds peer error targeting.
- `rxrpc_disconnect_client_call()` releases a channel after call completion and may pass it to a waiting call.
- `rxrpc_deactivate_bundle()` removes inactive nonexclusive bundles from the local rbtree.
- `rxrpc_discard_expired_client_conns()` and `rxrpc_clean_up_local_conns()` reap idle or all client connections.
- Internal helpers allocate connections, test reuse eligibility, add bundle slots, activate channels, unidle connections, unbundle connections, and destroy client connection IDs.

## Control Flow

Client calls first obtain a bundle with `rxrpc_look_up_bundle()`. Exclusive calls get a private bundle; shared calls search `local->client_bundles` by peer, key, security level, and upgrade flag, then insert a candidate if none exists. The call is queued to `local->new_client_calls`, and the I/O thread calls `rxrpc_connect_client_calls()`.

For each waiting call, the I/O thread moves it to the bundle wait list, ensures the bundle has usable connection capacity, and calls `rxrpc_activate_channels()`. Capacity comes from `bundle->avail_chans`; if no reusable connection exists, `rxrpc_add_conn_to_bundle()` allocates one using an ID from `local->conn_ids`. `rxrpc_activate_one_channel()` assigns CID, call ID, service ID, congestion state, connection reference, channel pointer, starts timers, and transitions the call to client send state.

When a call disconnects, `rxrpc_disconnect_client_call()` handles unassigned waiting calls, records final state for exposed calls, handles service-upgrade probing, passes the channel directly to a waiting call when possible, otherwise schedules a short delayed final ACK and marks the channel available. If all channels are idle, the connection enters `local->idle_client_conns` with an extra ref and the reap timer is reduced.

Idle reaping walks the idle list, using normal or fast expiry depending on connection pressure, unbundles expired connections, drops IDR IDs, and releases idle refs. Local cleanup sets `kill_all_client_conns`, stops the timer, and discards all idle connections.

## Dependencies

The file depends on IDR allocation, rbtrees, list management, timers, jiffies, atomics/refcounts, keys, peer/local refs, security selection, connection object allocation, delayed final ACK processing, and call state from `call_object.c`. It also relies on the I/O thread as the serialization point for channel assignment.

## Integration Points

`call_object.c` queues new client calls here after publishing them. `call_event.c` exposes client calls when the first DATA is transmitted. `conn_object.c` calls `rxrpc_disconnect_client_call()` during call disconnect and `rxrpc_kill_client_conn()` during connection destruction. Sysctl code exposes the reaping tunables. Output and input paths use the channel and call IDs assigned here.

## Risks

Connection reuse is subtle. Reusing a connection after `DONT_REUSE`, epoch mismatch, aborted state, wide IDR cursor drift, or call counter overflow can corrupt protocol sequencing. Channel handoff must not increment call counters until exposure. Delayed final ACK suppression by a follow-on DATA packet depends on clearing the right final-ACK flag. Bundle active/ref counts determine rbtree removal and can leak or prematurely free bundles. Idle reaping is non-reentrant-sensitive and must preserve the extra cache-link ref.

## Test and Build Signals

Signals include many parallel client calls sharing up to four channels per connection, exclusive calls not sharing, connection reuse across sequential calls, correct final ACK retransmission or suppression, service-upgrade probing behavior, forced fast reaping under high connection counts, clean local endpoint teardown, and no leaked IDs in `rxrpc_destroy_client_conn_ids()`. Packet-loss tests should verify retransmission of final terminal packets after call records are gone.
