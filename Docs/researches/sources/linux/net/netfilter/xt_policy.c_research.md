# Research: sources/linux/net/netfilter/xt_policy.c

## Purpose
`xt_policy.c` implements the `policy` match for IPsec/XFRM policy state. It matches inbound security paths or outbound transform destination chains.

## Important APIs/data structures
The module consumes `struct xt_policy_info` and `struct xt_policy_elem`. Helpers include `xt_addr_cmp()`, `match_xfrm_state()`, `match_policy_in()`, `match_policy_out()`, and `policy_mt()`.

## Control flow
Check hooks reject output-policy matches in prerouting/input and input-policy matches in postrouting/output. Checkentry requires an in/out direction and validates element count. Packet matching inspects `skb_sec_path()` for inbound packets or walks `skb_dst(skb)->xfrm` child chain for outbound packets, honoring strict order and match-none semantics.

## Dependencies
Dependencies include x_tables, XFRM state and destination APIs, skb security path metadata, and IPv4/IPv6 address comparison helpers.

## Integration points
Aliases `ipt_policy` and `ip6t_policy` expose the match. It integrates IPsec tunnel/transport metadata with packet filtering.

## Risks
Policy visibility is hook dependent. Strict matching depends on transform order and configured element count. Outbound matching assumes destination metadata is present.

## Test/build signals
Build requires XFRM/IPsec and xtables. Tests should cover inbound/outbound policies, strict and non-strict modes, match-none, address/proto/mode/SPI/reqid predicates, invalid hook placement, and IPv4/IPv6 transforms.
