# Research: sources/linux/net/netfilter/ipset/ip_set_bitmap_ipmac.c

## Purpose
This module implements the `bitmap:ip,mac` ipset type for IPv4 address and Ethernet MAC pairs over a bounded IPv4 range. It supports incomplete entries where an IP is present before the MAC is filled, allowing kernel packet matching to complete the element.

## Important APIs/Data Structures
- `struct bitmap_ipmac` stores the bitmap, IPv4 range, element count, memory size, GC timer, owning set, and extension storage.
- `struct bitmap_ipmac_elem` stores an Ethernet address plus a `filled` state.
- `MAC_UNSET` and `MAC_FILLED` distinguish incomplete from complete elements.
- `IP_SET_BITMAP_STORED_TIMEOUT` enables stored timeout handling until a MAC is filled.

## Control Flow
Create parses IPv4 range or CIDR, allocates one element per IP, computes element size including `bitmap_ipmac_elem`, installs the generated variant, and starts timeout GC when needed. Kernel ADT extracts IPv4 and Ethernet source/destination MAC from the skb, rejects non-Ethernet or zero MAC packets, and dispatches. Userspace ADT can add/test/delete an IP with optional `ETHER`. Add can store IP-only state, fill a later MAC, replace a MAC with `exist`, or store a fully filled element.

## Dependencies
The module depends on Ethernet header helpers, ARP hardware type constants, IPv4 ipset parsing helpers, netlink attributes, the bitmap generator, and ipset extension/timeout helpers.

## Integration Points
`bitmap_ipmac_type` registers `bitmap:ip,mac` with features `IPSET_TYPE_IP | IPSET_TYPE_MAC` and dimension two. The generated variant handles common add/delete/test/list/head behavior, while local functions supply MAC-aware element state and netlink serialization.

## Risks
The two-phase MAC fill path clears the membership bit before copying the MAC because `memcpy` is not atomic, then sets state and reactivates through the generator. Incorrect memory ordering could expose partially copied MACs. Timeout handling differs for incomplete entries, so GC must skip unset MAC entries until activation. Kernel ADT requires valid skb MAC headers and Ethernet devices.

## Test/Build Signals
Build with `CONFIG_IP_SET_BITMAP_IPMAC`. Test IP-only adds, later packet-triggered MAC completion, explicit MAC adds, duplicate replacement with `exist`, timeout expiry for filled versus unfilled entries, and listing that omits `ETHER` for incomplete elements.
