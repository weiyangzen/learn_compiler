# Research: sources/linux/net/rxrpc/peer_object.c

## Purpose
This file manages remote RxRPC peer records. A peer represents a remote transport endpoint as seen from one local endpoint and stores address identity, references, routing-derived MTU state, congestion hints, service connections, keepalive linkage, and application data.

## Important APIs and Data Structures
The central structure is `struct rxrpc_peer`. Important APIs include `rxrpc_lookup_peer_rcu()`, `rxrpc_lookup_peer()`, `rxrpc_new_incoming_peer()`, `rxrpc_alloc_peer()`, `rxrpc_get_peer()`, `rxrpc_get_peer_maybe()`, `rxrpc_put_peer()`, `rxrpc_destroy_all_peers()`, `rxrpc_assess_MTU_size()`, and kernel exports for call peer/address/appdata/RTT access. Peer identity is hashed from local endpoint plus transport address.

## Control Flow
Lookup first computes a hash key and searches the namespace peer hash under RCU. If absent, it allocates a candidate, initializes header sizes and route MTU data, then rechecks under `peer_hash_lock` before inserting. Incoming peers are inserted from prevalidated non-reentrant input context. The final `put` removes the peer from the hash and keepalive list before RCU freeing. MTU assessment probes the route table, accounts for IP/UDP/RxRPC headers, and seeds PMTU discovery bounds.

## Dependencies
The file depends on IPv4/IPv6 routing APIs, hash tables, RCU, local endpoint references, peer keepalive lists initialized by `net_ns.c`, tracepoints, and kernel RxRPC public APIs.

## Integration Points
Peers are used by connections, calls, output path MTU decisions, peer events, `/proc/net/rxrpc/peers`, and kernel consumers such as AFS. Application data helpers allow an in-kernel service to associate its own state with a peer without RxRPC taking ownership.

## Risks
Peer matching includes the local endpoint, so otherwise identical remote addresses are distinct across locals. Route lookup failures leave conservative MTU defaults. Header-size accounting directly affects `max_data`; mistakes can produce oversized UDP packets. Appdata is an unmanaged integer-sized value, so lifetime is the caller's responsibility.

## Test and Build Signals
Runtime signals include peer reuse across multiple calls to the same remote endpoint, no duplicate peers under lookup races, route-derived MTU values, `/proc/net/rxrpc/peers` entries, refcount cleanup on connection/call teardown, exported peer appdata round trips, and leak reports from `rxrpc_destroy_all_peers()`.
