# Research: sources/linux/include/net/arp.h

## Purpose

This header exposes IPv4 ARP neighbor-table support to the networking stack. It provides lookup helpers, confirmation helpers, packet creation/transmission APIs, ioctl handling, multicast mapping, interface teardown, and invalidation hooks.

## Important APIs/Data Structures

The exported `arp_tbl` is the ARP neighbor table. `arp_hashfn()` hashes an IPv4 key with the netdevice pointer and per-table random seed. `__ipv4_neigh_lookup_noref()` performs a no-reference lookup, mapping loopback and point-to-point keys to `INADDR_ANY`. `__ipv4_neigh_lookup()` wraps the no-ref lookup with RCU and increments the neighbor refcount if possible. Public APIs include `arp_init`, `arp_ioctl`, `arp_send`, `arp_mc_map`, `arp_ifdown`, `arp_invalidate`, `arp_create`, and `arp_xmit`.

## Control Flow

Callers can look up an existing neighbor under RCU, confirm reachability with `__ipv4_confirm_neigh`, create ARP packets with `arp_create`, and transmit them through `arp_xmit` or `arp_send`. Device shutdown uses `arp_ifdown`, and route/neighbour maintenance can invalidate specific ARP entries through `arp_invalidate`.

## Dependencies

The header depends on ARP UAPI definitions, hashing helpers, netdevice flags, the neighbor subsystem, RCU, and refcounting. The lookup implementation is compiled only under `CONFIG_INET`; without it, the no-ref lookup returns `NULL`.

## Integration Points

IPv4 routing, neighbor discovery, device teardown, ioctl paths, and ARP packet output use this contract. Multicast mapping integrates IPv4 multicast addresses with device hardware addressing. The neighbor table hooks connect ARP with generic neighbor cache logic.

## Risks

No-reference lookups require RCU protection and cannot be retained after the read-side critical section. Refcount acquisition can fail if an entry is being destroyed. The special loopback/point-to-point key mapping must stay consistent with neighbor table expectations. Code using lookup helpers must be guarded correctly when `CONFIG_INET` is disabled.

## Test/Build Signals

Build signals include `CONFIG_INET=y` and disabled-INET builds. Runtime signals include ARP resolution, neighbor confirmation, ARP ioctl behavior, multicast address mapping, interface-down cleanup, forced invalidation, and correct packet creation/transmission on Ethernet-like devices.
