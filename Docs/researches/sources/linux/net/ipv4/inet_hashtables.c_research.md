# Research: sources/linux/net/ipv4/inet_hashtables.c

## Purpose

`inet_hashtables.c` implements the generic INET transport hash tables for local binds, listeners, established sockets, request sockets, and timewait sockets. It provides hashing functions, bind bucket lifecycle, listener lookup including reuseport and BPF `sk_lookup`, established lookup, connect-time ephemeral port selection, socket hash/unhash, bind-address updates, per-net hashinfo allocation, and ehash lock allocation.

## Important APIs/Data Structures

- Exported APIs include `inet_ehashfn()`, `inet_bind_bucket_create()`, `inet_bind_bucket_destroy()`, `inet_put_port()`, `__inet_inherit_port()`, `inet_lookup_reuseport()`, `__inet_lookup_listener()`, `sock_gen_put()`, `sock_edemux()`, `__inet_lookup_established()`, `inet_ehash_insert()`, `inet_hash()`, `inet_unhash()`, `inet_bind2_bucket_match_addr_any()`, `inet_bind2_bucket_find()`, `inet_bhash2_addr_any_hashbucket()`, `inet_bhash2_update_saddr()`, `inet_bhash2_reset_saddr()`, `inet_hash_connect()`, `inet_hashinfo2_init()`, `inet_ehash_locks_alloc()`, `inet_pernet_hashinfo_alloc()`, and `inet_pernet_hashinfo_free()`.
- `struct inet_hashinfo` contains bind hash (`bhash`), address-specific bind hash (`bhash2`), listener hash (`lhash2`), established hash (`ehash`), and ehash lock striping.
- `struct inet_bind_bucket` groups sockets by netns, local port, and l3mdev. `struct inet_bind2_bucket` further splits by local receive address and owns the bound socket list.
- Established/listener hash chains use nulls hlist nodes for RCU-safe restartable lookups.
- `table_perturb` is a large randomized array used by RFC 6056-style connect port selection.

## Control Flow

- Bind bucket creation inserts primary buckets under bhash locks and secondary buckets under bhash2 locks. Destroy paths either free empty buckets or mark buckets as unusable (`fastreuse = -1`) when only connect-bind sockets remain.
- `inet_put_port()` removes a socket from bind2 owners, clears `inet_num` and connect-bind lock bits, destroys empty/retired buckets, and is wrapped with local BH disable.
- `__inet_inherit_port()` attaches a child socket to the listener's bind buckets, with special handling for transparent proxy cases where child and listener local ports differ.
- Listener lookup first optionally runs BPF `sk_lookup`; otherwise it searches the specific address listener bucket then wildcard address bucket, scores candidates by netns, port, address, bound device, IPv4 preference, and incoming CPU, and applies reuseport selection when present.
- Established lookup computes the ehash from reversed local/remote tuple, walks under RCU, takes a refcount if tuple still matches, and restarts on nulls mismatch.
- `inet_ehash_insert()` publishes a full/request/timewait socket into ehash or replaces an old socket, optionally detecting duplicates. `inet_ehash_nolisten()` handles failure by closing and destroying the socket.
- `inet_hash()` hashes listeners into lhash2 and non-listeners into ehash. `inet_unhash()` removes either listener or established sockets, stopping reuseport listener state as needed.
- `__inet_hash_connect()` selects ephemeral connect ports using local/per-socket ranges, reserved-port skipping, randomized offset and optional randomized scan step, optimistic RCU checks, locked rechecks, bind bucket creation, ehash insertion, and optional timewait recycling.

## Dependencies

- Depends on socket core hash/list primitives, TCP death row/timewait support, `inet_connection_sock.c` fastreuse update helpers, IPv6 hash helpers when enabled, reuseport infrastructure, BPF `sk_lookup`, secure sequence/port randomization, l3mdev, RPS, route CPU hints, and memory allocation helpers for large per-net tables.
- Uses RCU, bottom-half spin locks, nulls list restart logic, refcounts, per-net hash mixing, and NUMA-aware/vmalloc allocation paths.

## Integration Points

- TCP and other INET transports call these routines for bind, listen hash, connect hash, accept child inheritance, packet demux, and socket teardown.
- `inet_connection_sock.c` relies on bind bucket helpers and bhash2 address matching during `bind()` and listen start.
- `inet_timewait_sock.c` uses bind and ehash operations to replace full sockets with timewait sockets and later unhash them.
- IPv4 input early demux uses `__inet_lookup_established()` and listener lookup paths are used by TCP receive.
- Per-network namespace hashinfo allocation supports isolated ehash tables when needed.

## Risks

- Lock order between bhash, bhash2, ehash, and listener hash locks is delicate and differs for listener/non-listener paths.
- RCU nulls list lookups must revalidate tuple after taking references; missing revalidation can return moved or freed sockets.
- Ephemeral port selection balances privacy, reserved ports, per-socket local ranges, parity separation from bind users, and timewait recycling. Small changes can create port collisions or reduce randomness.
- Bind-address updates allocate a replacement bind2 bucket before mutation; allocation failure during reset intentionally unbinds to avoid inconsistent bhash2 state.
- Reuseport group setup must match family, IPv6-only flag, bound device, bind bucket, UID, and receive address; wrong grouping can misroute connections.

## Test/Build Signals

- Build coverage should include IPv4, optional IPv6, reuseport, BPF `sk_lookup`, l3mdev, and per-net hashinfo users.
- Runtime validation includes massive bind/connect stress, SO_REUSEPORT listener groups, dual-stack wildcard/specific binds, transparent proxy child inheritance, timewait recycling, listener lookup by specific/wildcard address, and netns teardown.
- Useful failure signals are `EADDRINUSE`, `EADDRNOTAVAIL`, duplicate established socket detection, `LINUX_MIB_TIMEWAITRECYCLED`, orphan close paths after ehash insert failure, and lockdep reports around hash locks.
