# Research: sources/linux/net/netfilter/ipset/ip_set_bitmap_ip.c

## Purpose
This module implements the `bitmap:ip` ipset type for IPv4 addresses or IPv4 network addresses within a bounded range. It stores membership in a bitmap and delegates common set behavior to `ip_set_bitmap_gen.h`.

## Important APIs/Data Structures
- `struct bitmap_ip` stores the member bitmap, first/last IPv4 range, element count, hosts per subnet, memory size, netmask, GC timer, owning set, and extensions.
- `struct bitmap_ip_adt_elem` carries the computed bitmap ID.
- `ip_to_id()` maps a host-order IPv4 address to a bitmap index using the configured netmask and host stride.
- `bitmap_ip_type` registers the `bitmap:ip` type with revision range 0..3.

## Control Flow
Create parses `IPSET_ATTR_IP` plus either `IP_TO` or `CIDR`, applies optional netmask, computes element count, allocates the map and bitset, sets the generated bitmap variant, and starts GC when timeout is configured. Kernel ADT reads the packet IPv4 address, checks the range, computes the ID, and calls the generated operation. Userspace ADT parses one address, a range, or CIDR and loops over matching hosts for add/delete while test uses one computed ID.

## Dependencies
The module depends on IPv4 packet helpers, netlink attribute parsing, `pfxlen.h` masking helpers, ipset core allocation/extension helpers, and the bitmap generator template.

## Integration Points
It registers through `ip_set_type_register()` and is built by `CONFIG_IP_SET_BITMAP_IP`. Xtables/nft users reach it through the core ipset `kadt` and `uadt` dispatch paths. Listing and header replies emit `IPSET_ATTR_IP`, `IPSET_ATTR_IP_TO`, and optional `IPSET_ATTR_NETMASK`.

## Risks
Range and netmask arithmetic can overflow or produce too many elements; the code rejects ranges above `IPSET_BITMAP_MAX_RANGE + 1`. Zero/invalid CIDRs and netmasks return protocol-specific errors. Userspace range loops rely on host stride and `before()` handling to avoid wraparound bugs.

## Test/Build Signals
Build with `CONFIG_IP_SET_BITMAP_IP`. Exercise create with address ranges, CIDRs, netmask mode, timeout, counters, comments, and skbinfo. Add/delete/test/list should validate range boundaries, timeout expiry, duplicate add behavior with and without `exist`, and memory-size reporting.
