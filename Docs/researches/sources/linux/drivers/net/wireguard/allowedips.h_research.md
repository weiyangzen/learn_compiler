# Research: sources/linux/drivers/net/wireguard/allowedips.h

## Purpose
`allowedips.h` declares the WireGuard allowed-IPs trie data structures and public APIs used to insert, remove, enumerate, and look up peer ownership of IPv4/IPv6 prefixes.

## Important APIs/data structures
`struct allowedips_node` contains an RCU peer pointer, two RCU child pointers, CIDR and bit-selection metadata, a 16-byte aligned key buffer, a packed parent pointer/bit field, and a union for peer-list or RCU-free linkage. `struct allowedips` stores IPv4 and IPv6 roots plus a sequence counter and is explicitly aligned because parent pointers pack low bits. Public APIs cover init/free, v4/v6 insert/remove, remove-by-peer, node readback, destination/source skb lookup, slab init/uninit, and optional DEBUG selftest.

## Control flow
The header has no executable flow. It defines the contracts implemented by `allowedips.c` and consumed by WireGuard peer, netlink, send, and receive code.

## Dependencies
It depends on Linux mutex, IPv4, and IPv6 headers, RCU annotations through pointer types, `struct wg_peer`, `struct sk_buff`, and address structures.

## Integration points
Peers maintain an `allowedips_list` that stores nodes declared here. Packet paths receive strong peer references from lookup APIs. Configuration paths use insert/remove APIs while holding the appropriate mutex.

## Risks
The `parent_bit_packed` alignment requirement is easy to violate if structure alignment changes. The node union means a node cannot simultaneously be on a peer list and queued for RCU free. Callers must respect the note that `wg_allowedips_read_node()` requires an aligned IP buffer.

## Test/build signals
Build signals include successful compilation of all users of these prototypes and optional DEBUG selftest declaration. Runtime signals include correct prefix enumeration and source/destination peer lookup behavior.
