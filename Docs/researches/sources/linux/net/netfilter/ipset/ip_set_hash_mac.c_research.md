# Research: sources/linux/net/netfilter/ipset/ip_set_hash_mac.c

## Purpose
This file implements the `hash:mac` ipset type. It stores Ethernet MAC addresses and allows packet-path matching against source or destination L2 addresses.

## Important APIs/Data Structures
`struct hash_mac4_elem` stores six Ethernet bytes inside a union padded to two `__be32` words because the generated hash backend assumes nonzero fixed-size elements. `hash_mac4_data_equal` uses `ether_addr_equal`, and `hash_mac4_data_list` emits `IPSET_ATTR_ETHER`. The file defines `IP_SET_PROTO_UNDEF` because the set is not IP-protocol specific, and registers `hash_mac_type` with `IPSET_TYPE_MAC`, dimension one, and revision support for bucket-size/initval.

## Control Flow
`hash_mac4_kadt` validates that the skb has an Ethernet device, a set MAC header, and at least `ETH_HLEN` bytes. It copies source or destination MAC according to `IPSET_DIM_ONE_SRC`, rejects the all-zero address, then dispatches to generated ADT logic. `hash_mac4_uadt` validates the `ETHER` netlink attribute length, loads extensions, rejects zero MAC, and calls the generated add/delete/test handler.

## Dependencies
The module depends on Linux Ethernet helpers, skb MAC-header helpers, netlink attributes, ipset core, `ip_set_hash.h`, and `ip_set_hash_gen.h`.

## Integration Points
The module registers as `ip_set_hash:mac`, making it available to ipset userspace and packet classifiers that can supply source/destination MAC dimension flags. It supports standard ipset extensions such as timeout, counters, comments, and skbinfo.

## Risks
The packet path only works when an Ethernet MAC header is present; routed or locally generated packets without a MAC header return `-EINVAL`. Zero MAC addresses are explicitly invalid. There is only one generated variant even though it is named with the `4` suffix, so readers should not infer IPv4-only semantics.

## Test/Build Signals
Build by compiling ipset hash modules and loading `hash:mac`. Runtime checks should add/list/delete MACs from userspace, reject zero-length or wrong-length attributes, reject `00:00:00:00:00:00`, and verify source/destination packet matching on Ethernet frames.
