# Research: sources/linux/net/ipv6/netfilter/nft_fib_ipv6.c

## Purpose
This file implements IPv6 support for the nftables `fib` expression. It performs IPv6 FIB lookups to return route address type, output interface index, or output interface name for nft rules.

## Important APIs/Data Structures
The main evaluators are exported as `nft_fib6_eval_type()` and `nft_fib6_eval()`. `nft_fib6_flowi_init()` builds a `flowi6` from expression flags, packet headers, marks, and selected input/output device. `nft_fib6_type` registers expression name `fib` for `NFPROTO_IPV6`, while two ops structures select address-type versus interface-result behavior.

## Control Flow
Initialization is handled by generic `nft_fib_init()` after `nft_fib6_select_ops()` validates the requested result type. At evaluation time, the code reads the IPv6 header with `skb_header_pointer()`, builds lookup flow state, and calls `fib6_lookup()` with no-reference lookup flags. Address-type evaluation maps local, anycast, multicast, unicast, reject, blackhole, prohibit, throw, and unreachable cases to route type values. Interface evaluation skips simple cases via `nft_fib_can_skip()`, handles ICMPv6 link-local duplicate-address-detection-like packets specially, rejects local/anycast/reject routes, then stores either the nexthop device or the requested matching device.

## Dependencies
It depends on nftables core FIB helpers, IPv6 FIB and route lookup APIs, l3mdev helpers, netfilter IPv6 address checking, skb header access, and route flag definitions.

## Integration Points
The module exposes `MODULE_ALIAS_NFT_AF_EXPR(10, "fib")` and is selected for IPv6 nft fib rules. It integrates with the route table and device model, including l3 master devices and sibling nexthops.

## Risks
Flow construction is sensitive to `saddr` versus `daddr` lookups and `iif`/`oif` flags. Link-local destinations require interface-constrained lookup. Multipath sibling handling must check all sibling nexthop devices. Header pull failure sets `NFT_BREAK`, which stops expression evaluation for malformed packets.

## Test/Build Signals
Signals include nft fib rules returning expected route types, output interface index/name results, behavior with marks and l3mdev devices, link-local lookups requiring an interface, reject/blackhole/prohibit route mappings, and malformed skb header tests producing `NFT_BREAK`.
