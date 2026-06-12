# Research: sources/linux/net/ipv4/inet_connection_sock.c

## Purpose

`inet_connection_sock.c` implements shared IPv4/IPv6 connection-oriented socket support for INET transports, especially TCP-like listeners and children. It owns local port acquisition, bind conflict detection, accept queue waiting/removal, request socket allocation and retransmission timers, listener start/stop behavior, child socket cloning, forced teardown preparation, route construction for requests/children, and PMTU cache refresh for connected sockets.

## Important APIs/Data Structures

- Exported APIs include `inet_sk_get_local_port_range()`, `inet_csk_get_port()`, `inet_csk_accept()`, `inet_csk_route_child_sock()`, `inet_reqsk_alloc()`, `__reqsk_free()`, `inet_csk_reqsk_queue_add()`, `inet_csk_destroy_sock()`, `inet_csk_prepare_forced_close()`, and request queue helpers such as `inet_csk_reqsk_queue_drop()`.
- Core data structures are `struct sock`, `struct inet_sock`, `struct inet_connection_sock`, `struct inet_bind_bucket`, `struct inet_bind2_bucket`, `struct request_sock`, `struct inet_request_sock`, and `struct request_sock_queue`.
- Bind state is split between primary bind buckets (`icsk_bind_hash`) and address-aware secondary buckets (`icsk_bind2_hash`). Fast path fields such as `fastreuse`, `fastreuseport`, `fastuid`, and cached receive addresses summarize whether later bind checks can skip full owner scans.
- Request sockets are embedded pseudo-sockets with timers, listener references, retransmit counters, SYN cookie metadata, optional saved SYN data, route option references, and, for TCP Fast Open, links to partially established children.

## Control Flow

- Port binding starts in `inet_csk_get_port()`. Explicit ports find or create bind buckets and run conflict checks; automatic binding calls `inet_csk_find_open_port()`, scans the configured local port range with randomized odd parity, skips reserved ports, checks address-any conflicts, and falls back to relaxed reuse when `ip_autobind_reuse` permits it.
- Bind conflict logic compares bound device, address family, IPv6-only behavior, wildcard receive addresses, reuse/reuseport flags, UID, and TCP state. `inet_bhash2_addr_any_conflict()` separately checks wildcard address buckets to avoid deadlocks across bhash2 locks.
- `inet_csk_accept()` validates a listening socket, optionally waits in `inet_csk_wait_for_connect()`, removes an accepted request, handles TCP Fast Open request lifetime, initializes child locks, and returns the established child.
- Request lifecycle begins with `inet_reqsk_alloc()`, then `inet_csk_reqsk_queue_hash_add()` inserts into the established hash and arms `reqsk_timer_handler()`. The timer recalculates SYN-ACK expiry/resend behavior, prunes overloaded queues, retransmits SYN-ACKs, and can migrate requests across reuseport listeners.
- Listener startup initializes the accept queue and delayed-ACK state, enters `TCP_LISTEN`, acquires a port through the protocol `get_port`, and hashes the listener. Listener stop drains accepted children and Fast Open reset queues, trying reuseport migration before destroying children.
- `inet_csk_clone_lock()` clones listener state into a child, copies remote/local tuple data from the request, clears listener-only state, initializes child request state, and invokes ULP/security clone hooks.

## Dependencies

- Depends on INET hash table routines from `inet_hashtables.c`, timewait support from `inet_timewait_sock.c`, IPv4 routing (`ip_route_output_flow()`), XFRM and LSM flow classification, TCP state/timer helpers, TCP ECN/Fast Open helpers, reuseport migration/selection, IPv6 address helpers when enabled, and socket ULP clone hooks.
- Uses kernel timers, wait queues, RCU-protected reuseport callbacks/options, refcounts, bottom-half spin locks, and memory barriers (`smp_store_release`, `smp_load_acquire`, `smp_wmb`) for publication and timer state.

## Integration Points

- Called by TCP and other INET connection-oriented protocols for bind/listen/accept, request socket allocation, SYN-ACK retransmission, child creation, and socket destruction.
- Cooperates with `inet_hashtables.c` through bind bucket creation, bhash2 address buckets, established hash insertion, and listener hashing.
- Interacts with route and IP option code when routing SYN-ACKs and children, including strict source route rejection and `IPSTATS_MIB_OUTNOROUTES`.
- Reuseport integration enables request and child migration when listeners close or when ownership moves during hashdance.
- ULP integration requires clone-capable ULPs before listen and clones ULP state into children.

## Risks

- Lock ordering across primary bind buckets, bhash2 buckets, and established hash locks is subtle; wildcard conflict checks are intentionally split to avoid deadlocks.
- Request timer paths handle listener closure, reuseport migration, retransmit expiry, and ehash ownership races. Refcount mistakes can cause request leaks or use-after-free.
- Fast reuse summaries must stay conservative. An incorrect `fastreuseport` state could allow duplicate binds or reject valid reuseport groups.
- TCP Fast Open accepts deliberately leave request freeing to later ACK/abort paths by nulling `req->sk`; this is fragile around queue removal and listener shutdown.
- Route option handling for strict source route and request options must remain under RCU and release route references correctly on failures.

## Test/Build Signals

- Build coverage needs `CONFIG_INET`, TCP, and optional `CONFIG_IPV6`; this file uses many IPv6 guarded paths.
- Useful runtime signals are bind/listen/connect stress, SO_REUSEADDR/SO_REUSEPORT combinations, IPv4/IPv6 wildcard binds, per-socket `IP_LOCAL_PORT_RANGE`, listener close under pending SYNs, TCP Fast Open accept, and SYN flood timer behavior.
- Kernel counters such as `LINUX_MIB_TCPMIGRATEREQSUCCESS`, `LINUX_MIB_TCPMIGRATEREQFAILURE`, `IPSTATS_MIB_OUTNOROUTES`, and backlog/accept queue behavior are practical validation points.
