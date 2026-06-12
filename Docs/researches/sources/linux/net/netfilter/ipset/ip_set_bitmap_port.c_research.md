# Research: sources/linux/net/netfilter/ipset/ip_set_bitmap_port.c

## Purpose
This module implements the `bitmap:port` ipset type for TCP/UDP port ranges. It stores membership in a bitmap indexed by host-order port number offset.

## Important APIs/Data Structures
- `struct bitmap_port` stores the member bitmap, first/last port, element count, memory size, GC timer, owning set, and extensions.
- `struct bitmap_port_adt_elem` carries the bitmap ID.
- `port_to_id()` maps a port to a bitmap offset.
- `ip_set_get_ip_port()` wraps IPv4/IPv6 port extraction and admits only TCP and UDP for packet-side matching.

## Control Flow
Create parses required `PORT` and `PORT_TO`, normalizes range ordering, allocates map and bitmap, sets the generated bitmap variant, and initializes timeout GC if requested. Kernel ADT extracts the source or destination port from the skb based on ipset flags, validates the configured range, computes the ID, and dispatches. Userspace ADT validates port attributes, optionally loops over a port range for add/delete, and tests one port directly.

## Dependencies
The module depends on `ip_set_getport.h` helpers implemented in `ip_set_getport.c`, netlink attribute helpers, ipset core extension helpers, and `ip_set_bitmap_gen.h`.

## Integration Points
`bitmap_port_type` registers as `bitmap:port` with `IPSET_TYPE_PORT` and `NFPROTO_UNSPEC` family, so it can match IPv4 or IPv6 packets when a transport port can be extracted.

## Risks
Packet-side matching rejects non-TCP/UDP even though the lower helper can represent other protocols such as ICMP type/code. Userspace creation requires both endpoints, so missing or host/network byte order mistakes result in protocol errors. Range loops use a 32-bit variable to avoid 16-bit wraparound.

## Test/Build Signals
Build with `CONFIG_IP_SET_BITMAP_PORT`. Test create with reversed ranges, add/delete/test single ports and ranges, IPv4 and IPv6 packet matching, non-TCP/UDP rejection, timeout expiry, and list/header netlink output for `PORT` and `PORT_TO`.
