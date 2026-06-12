# Research: sources/linux/include/net/inet6_hashtables.h

## Purpose
Defines IPv6 socket hash lookup helpers and matching logic for established, listener, reuseport, and skb-steal paths.

## Important APIs/Data Structures
`__inet6_ehashfn()` hashes local/foreign address hashes and ports. `inet6_ehashfn_t` describes protocol hash functions, with `inet6_ehashfn` and indirect-call `udp6_ehashfn`. APIs include established lookup, listener lookup, reuseport lookup, SK_LOOKUP BPF hook lookup, full `inet6_lookup()`, and inline skb lookup helpers.

## Control Flow
Lookup first tries skb socket stealing. If a prefetched full socket is a TCP listener or UDP closed socket, reuseport selection may replace it. Otherwise lookup searches established sockets, then listener sockets, setting a `refcounted` flag according to the returned socket class.

## Dependencies
Enabled only with IPv6. Includes IPv6, jhash, `inet_sock`, IPv6 helpers, and net namespace hash secret support.

## Integration Points
Used by IPv6 TCP/UDP receive demux, reuseport, BPF SK_LOOKUP, established hash tables, and listener lookup. `inet6_match()` ties socket comparison to namespace, family, ports, IPv6 addresses, and bound-device rules from `inet_sock.h`.

## Risks
Refcount ownership differs between established and listener results; callers must honor `refcounted`. Reuseport replacement assumes the original stolen socket is not refcounted. Bound-device matching must account for both `dif` and `sdif`.

## Test/Build Signals
Signals include IPv6 TCP/UDP receive demux, reuseport distribution, BPF SK_LOOKUP behavior, bound-device/l3mdev tests, and races around listener-to-established transitions.
