# Research: sources/linux/net/netfilter/nft_rt.c

## Purpose
`nft_rt.c` implements the nftables `rt` expression, which reads route-derived metadata from the skb destination and stores it into nft registers. It supports route classid, IPv4/IPv6 nexthop, calculated TCP MSS, and optional XFRM presence.

## Important APIs/Data Structures
`struct nft_rt` stores the requested `enum nft_rt_keys` key and destination register. `nft_rt_get_eval()` is the runtime entry point. `get_tcpmss()` computes MSS from the current skb destination MTU and a reverse-route lookup. `nft_rt_policy`, `nft_rt_get_init()`, `nft_rt_get_dump()`, and `nft_rt_validate()` implement netlink and hook handling.

## Control Flow
Initialization requires key and destination register attributes, maps each supported key to its result length, and validates the destination register store. Evaluation requires `skb_dst(skb)`, then switches on key. Nexthop keys require matching packet family; TCPMSS stores a 16-bit MSS calculated from MTU minus minimum IP/TCP header length; XFRM stores a boolean. Missing dst, wrong family, or unsupported key breaks evaluation. Validation limits use to IPv4, IPv6, or inet families and restricts TCPMSS to forward, local-out, and postrouting hooks.

## Dependencies
The file depends on dst/route APIs, IPv4 and IPv6 route helpers, optional route classid and XFRM config, nf_tables register helpers, and `nf_route()` for reverse route MTU lookup.

## Integration Points
The expression registers as `"rt"` and feeds route properties into registers for later comparisons, maps, verdict decisions, or payload manipulation. It depends on earlier routing resolution having attached an skb destination.

## Risks
TCPMSS uses a reverse route lookup and falls back to `TCP_MSS_DEFAULT` when MTU is too small or out of 16-bit range. Nexthop keys are family-specific and break on mismatch. `skb_dst()` may be absent at early hooks. Optional keys exist only under their kernel config guards, so userspace availability varies by build.

## Test/Build Signals
Tests should cover IPv4/IPv6 nexthop, TCPMSS in allowed and disallowed hooks, no-dst packets, classid builds, XFRM builds, register length dumping, and family mismatch behavior.
