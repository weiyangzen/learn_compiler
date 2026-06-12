# Research: sources/linux/net/ipv6/inet6_hashtables.c

## Purpose
`inet6_hashtables.c` implements IPv6 transport socket hash helpers for established lookup, listener lookup, reuseport selection, BPF socket lookup integration, and connect-time uniqueness checks. It is shared by TCPv6 and related INET6 transport paths.

## Important APIs/Data Structures
`inet6_ehashfn()` computes the established-socket hash from namespace mix, local/remote IPv6 addresses, local port, and remote port. `__inet6_lookup_established()` searches the ehash nulls list and returns a refcounted matching socket. `inet6_lookup_listener()` searches listening sockets, including BPF sk_lookup and reuseport handling. `inet6_hash_connect()` allocates/connects an ephemeral local port and inserts the socket into the established table.

Key structures include `struct inet_hashinfo`, `struct inet_ehash_bucket`, `struct inet_listen_hashbucket`, `struct sock`, and `struct inet_timewait_sock`.

## Control Flow
Hash secrets are initialized once by `inet6_init_ehash_secret()`. Established lookup computes a hash for the reverse tuple used by incoming packets, walks the bucket under RCU/nulls semantics, refcounts the candidate, and revalidates the tuple after taking the reference.

Listener lookup first gives BPF `sk_lookup` a chance to redirect. It then searches the exact destination-address lhash2 bucket and falls back to the wildcard address bucket. Candidate scoring prefers matching namespace, port, IPv6 family, destination address, device binding, and current incoming CPU.

Connect hashing computes an IPv6-specific ephemeral-port offset when no local port is bound, initializes secrets, precomputes the hash for port zero, and delegates port search to `__inet_hash_connect()` with `__inet6_check_established()` as the conflict checker.

## Dependencies
The file depends on IPv4/INET shared hash infrastructure, IPv6 address matching, reuseport, BPF sk_lookup, secure sequence/port selection, TCP time-wait recycling helpers, namespace hash mixing, and RCU nulls-list traversal.

## Integration Points
Transport receive paths call lookup helpers to find established and listening sockets. TCP connect paths call `inet6_hash_connect()`. Reuseport programs and BPF sk_lookup can alter listener selection.

## Risks
Lookup races are controlled by refcount-after-match plus revalidation; removing that pattern can return freed or wrong sockets. Listener scoring must remain consistent with device binding and VRF/sdif behavior. Connect uniqueness must correctly handle time-wait sockets and local-port assignment before insertion.

## Test/Build Signals
Build signals include IPv6, TCP, reuseport, and optional BPF sk_lookup configurations. Runtime signals include IPv6 TCP connect/listen/accept, SO_REUSEPORT distribution, device-bound listeners, VRF/sdif lookups, and connect conflicts against established and time-wait sockets.
