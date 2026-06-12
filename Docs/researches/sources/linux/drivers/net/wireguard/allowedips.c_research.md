# Research: sources/linux/drivers/net/wireguard/allowedips.c

## Purpose
`allowedips.c` implements WireGuard's allowed-IPs routing and source-validation table. It stores IPv4 and IPv6 prefixes in compressed binary tries, supports insertion/removal by peer, longest-prefix lookup for packet source/destination addresses, RCU-safe readers, and slab-backed node allocation.

## Important APIs/data structures
The implementation operates on `struct allowedips` and `struct allowedips_node` from `allowedips.h`. A node stores an optional peer, two child pointers, CIDR/prefix metadata, key bits, packed parent pointer/child bit, and either peer-list linkage or RCU head. `node_cache` is a `kmem_cache` for nodes. Key helpers include `swap_endian()`, `common_bits()`, `prefix_matches()`, `node_placement()`, `add()`, `remove_node()`, `lookup()`, and public wrappers for v4/v6 insert, remove, lookup, read, free, and slab init/uninit.

## Control flow
Insertion converts network-order IPs into aligned host-order key bytes, increments the table sequence, finds placement, updates an exact node or allocates a new leaf and possibly an intermediate branching node, then links the node into the peer's allowed IP list. Lookup converts the skb source or destination address, walks the trie under RCU while tracking the deepest node with a peer, and returns a strong peer reference via `wg_peer_get_maybe_zero()`, retrying if the peer is being destroyed. Removal validates exact prefix and peer match, clears peer linkage, compresses single-child nodes, and frees removed nodes with RCU. Table free detaches peer-list entries and schedules root subtree freeing.

## Dependencies
The file depends on WireGuard peer reference/list fields, RCU APIs, mutex lockdep checks for writers, Linux IP/IPv6 header access, slab allocation, endian/unaligned helpers, and optional selftests included from `selftest/allowedips.c`.

## Integration points
Send and receive paths use `wg_allowedips_lookup_dst()` and `wg_allowedips_lookup_src()` to choose or validate peers for skbs. Netlink/configuration code uses insert/remove/read functions under the device lock. Peer teardown uses `wg_allowedips_remove_by_peer()`.

## Risks
The packed parent pointer uses low pointer bits; the header notes alignment constraints, especially on m68k. Writer functions assume the supplied mutex is held. Trie compression and RCU freeing are subtle and can produce use-after-free bugs if parent/child updates are wrong. Key byte order is intentionally transformed for efficient bit operations and must match readback/lookup paths.

## Test/build signals
Signals include successful slab init/uninit, DEBUG selftest coverage, correct longest-prefix routing for IPv4/IPv6, peer reference correctness during removal, and no RCU or lockdep warnings under concurrent lookup/configuration.
