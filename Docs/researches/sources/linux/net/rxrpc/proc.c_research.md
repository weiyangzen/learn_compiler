# Research: sources/linux/net/rxrpc/proc.c

## Purpose
This file implements `/proc/net/rxrpc` observability for calls, connections, bundles, peers, locals, and statistics. It provides seq_file iterators and formatting for live RxRPC namespace state plus a writable stats reset endpoint.

## Important APIs and Data Structures
Seq operation exports include `rxrpc_call_seq_ops`, `rxrpc_connection_seq_ops`, `rxrpc_bundle_seq_ops`, `rxrpc_peer_seq_ops`, and `rxrpc_local_seq_ops`. Stats helpers are `rxrpc_stats_show()` and `rxrpc_stats_clear()`. The file formats `struct rxrpc_call`, `struct rxrpc_connection`, `struct rxrpc_bundle`, `struct rxrpc_peer`, `struct rxrpc_local`, and per-namespace atomic counters.

## Control Flow
Each seq file starts at a namespace-owned list/hash/table, emits a header row, then prints one object per record under the appropriate RCU or lock protection. Call output includes endpoints, service id, connection/call ids, side, refs, state, abort code, Tx/Rx sequence windows, congestion window, serial, and receive timeout. Connection and bundle output print refs, activity, key serials, state, and channel ids. Peer/local output covers endpoint addresses, refs, MTU/RTT/RTO, active users, and queue depth. Stats output reads atomic counters; stats clear accepts only empty/newline writes and resets counters.

## Dependencies
This file depends on procfs seq helpers, namespace lookup through `seq_file_net()`, RxRPC state-name arrays, object lists and locks initialized elsewhere, key serial APIs, and stat fields in `struct rxrpc_net`.

## Integration Points
`net_ns.c` creates proc entries using these operations. The data displayed is maintained by local, peer, call, connection, output, input, ACK, jumbo, and I/O-thread paths. It is the primary non-trace runtime inspection surface for this subset.

## Risks
Proc output reads many fields that may change concurrently; locking and RCU must match each container. Formatting must stay in sync with object state enums and struct fields. Stats reset is namespace-local but global-looking to users in that namespace. Overly strict write validation can surprise tooling that writes non-newline data.

## Test and Build Signals
Signals include readable `/proc/net/rxrpc/{calls,conns,bundles,peers,locals,stats}`, sane header/row alignment, no crashes while objects churn under concurrent traffic, stats counters increasing during send/receive/ACK activity, and counters resetting only on valid writes to `stats`.
