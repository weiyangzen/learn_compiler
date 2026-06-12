# Research: sources/linux/net/netfilter/nft_fwd_netdev.c

## Purpose
`nft_fwd_netdev.c` implements netdev-family packet forwarding expressions. It supports simple device redirection and neighbor-based forwarding with IPv4 or IPv6 next-hop address handling.

## Important APIs/data structures
Private structures are `struct nft_fwd_netdev` for device-only forwarding and `struct nft_fwd_neigh` for neighbor forwarding. Key functions are `nft_fwd_netdev_eval()`, `nft_fwd_neigh_eval()`, `nft_fwd_select_ops()`, and `nft_fwd_netdev_offload()`.

## Control flow
The select path chooses neighbor ops if `NFTA_FWD_SREG_ADDR` is present, otherwise device-only ops if `NFTA_FWD_SREG_DEV` is present. Device forwarding reads an output ifindex, records ingress ifindex for ifb use, marks redirection, forwards to egress, and sets `NF_STOLEN`. Neighbor forwarding validates protocol, makes the IP header writable, decrements TTL or hop limit, checks recursion, resolves the output device, ensures headroom, assigns `skb->dev`, clears timestamp, and transmits with `neigh_xmit()`. Failures break or drop depending on safety.

## Dependencies
The file depends on nf_tables netdev support, nft offload, `nf_dup_netdev`, neighbor tables, IPv4/IPv6 headers, skb writability/head expansion, and per-CPU duplicate recursion tracking.

## Integration points
It registers netdev expression name `fwd` and alias `MODULE_ALIAS_NFT_AF_EXPR(5, "fwd")`. Device-only forwarding can offload as `FLOW_ACTION_REDIRECT` via `nft_fwd_dup_netdev_offload()`.

## Risks
Neighbor forwarding mutates TTL/hop limit and consumes the skb through `NF_STOLEN`; errors after expansion require careful verdict handling. Recursion limiting prevents forwarding loops. Device lookup is RCU-based and can fail. Offload applies only to device redirect, not neighbor forwarding.

## Test/build signals
Runtime tests should cover simple redirect, neighbor forward for IPv4 and IPv6, wrong protocol break, TTL/hop-limit drop, nonexistent device drop, insufficient headroom expansion, hook validation for netdev ingress/egress, and redirect offload generation.
