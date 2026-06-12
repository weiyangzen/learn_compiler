# Research: sources/linux/include/net/inet_hashtables.h

## Purpose
Defines IPv4/INET socket bind, listen, established hash table structures and lookup/bind/hash APIs.

## Important APIs/Data Structures
`inet_ehash_bucket`, `inet_bind_bucket`, `inet_bind2_bucket`, `inet_bind_hashbucket`, `inet_listen_hashbucket`, and `inet_hashinfo` represent established, bind, address-specific bind, and listener tables. Helpers compute bind hashes, ehash buckets/locks, combined address/port keys, and matching predicates. APIs allocate/free hash tables, create/destroy/find bind buckets, hash/unhash sockets, perform listener and established lookups, reuseport lookup, BPF SK_LOOKUP, skb-steal lookup, and connect-time port hashing.

## Control Flow
Bind paths find or create port buckets, optionally use address-specific `bhash2`, update fastreuse flags, and hash owners. Receive demux attempts stolen skb socket reuse, reuseport selection for eligible listener/UDP sockets, established lookup, then listener lookup. Connect paths call `inet_hash_connect()` to choose and validate a local port against established/timewait conflicts.

## Dependencies
Depends on interrupts, IP/IPv6 headers, lists, slab, socket/spinlock/wait primitives, `inet_connection_sock`, `inet_sock`, `ip.h`, route, TCP states, namespace hash secrets, refcounts, and byte order.

## Integration Points
Used by TCP and UDP IPv4 socket demultiplexing, bind conflict resolution, local port allocation, SO_REUSEADDR/SO_REUSEPORT behavior, l3mdev-bound sockets, BPF SK_LOOKUP, and timewait handling.

## Risks
Fastreuse flags encode bind conflict shortcuts and must be updated when owners change. Lookup refcount rules differ for established versus listener sockets. Nulls hash chains must tolerate sockets transitioning between tables. IPv6-compatible address handling affects shared code through config branches.

## Test/Build Signals
Signals include bind conflict matrices, address-specific bind behavior, SO_REUSEPORT selection, established/listener demux, connect port allocation, timewait conflict handling, BPF SK_LOOKUP, and race tests around hash/unhash.
