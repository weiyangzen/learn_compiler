# Research: sources/linux/net/netfilter/nft_xfrm.c

## Purpose
`nft_xfrm.c` implements the nftables `xfrm` expression for extracting IPsec/XFRM state fields into nft registers. It supports matching inbound security paths and outbound xfrm dst chains.

## Important APIs/Data Structures
`struct nft_xfrm` stores the requested key, destination register, direction, security path index (`spnum`), and result length. Supported keys include reqid, SPI, IPv4 source/destination, and IPv6 source/destination. It reads inbound state from `skb_sec_path()` and outbound state from `skb_dst()` / `struct xfrm_dst`.

## Control Flow
Init validates family, key, direction, optional `spnum`, and the destination register size. Address-key reads require that the state family matches the key and that the XFRM mode carries meaningful outer addresses (`BEET`, `TUNNEL`, or `IPTFS`). Evaluation dispatches by direction: inbound indexes `sec_path->xvec`, outbound walks the dst xfrm chain until the configured index. If no state or incompatible state is available, it returns `NFT_BREAK`; otherwise it writes the field to the destination register.

## Dependencies
The file depends on nf_tables core and Linux XFRM/IPsec state structures. It is family-generic across IPv4, IPv6, and inet.

## Integration Points
The expression is registered as `xfrm`. Validation constrains inbound use to prerouting, forward, and local-in hooks and outbound use to forward, local-out, and postrouting hooks.

## Risks
State indexing can fail on packets with shorter security paths or dst chains. Address reads must reject transport-mode state to avoid exposing meaningless addresses. The hook validation is important because inbound and outbound XFRM state is attached at different points in packet traversal.

## Test/Build Signals
Build with XFRM enabled, insert nft rules for each key and direction, verify netlink dump, and test IPsec tunnel/BEET/transport traffic at allowed and disallowed hooks. Include `spnum` boundary tests around `XFRM_MAX_DEPTH`.
