# Research: sources/linux/net/netfilter/nft_inner.c

## Purpose
`nft_inner.c` implements the `inner` expression, allowing nested payload or metadata expressions to operate on inner tunnel packet headers rather than the outer packet.

## Important APIs/data structures
Important structures include `struct nft_inner_tun_ctx_locked`, `struct nft_inner`, embedded `struct __nft_expr`, and `struct nft_expr_info`. It uses `struct nft_inner_tun_ctx` from nft payload/meta support. Key functions are `nft_inner_parse_l2l3()`, `nft_inner_parse_tunhdr()`, `nft_inner_parse()`, `nft_inner_eval()`, and `nft_inner_init()`.

## Control flow
Evaluation first asks payload code for an inner offset. It reuses a per-CPU cached tunnel context if the skb cookie and tunnel type match; otherwise it parses tunnel, link, network, and transport offsets based on configured flags. After parsing, it dispatches to embedded inner payload or inner meta evaluation and saves the context. Init validates flags, tunnel number, header size, and type, parses exactly one nested expression, accepts only `payload` or `meta`, and initializes the embedded expression in-place.

## Dependencies
The file depends on skb header access, VLAN/Ethernet/IP/IPv6/GRE/Geneve parsing, nft payload inner APIs, nft meta inner APIs, and local per-CPU locking.

## Integration points
It registers expression name `inner` and uses `nft_expr_inner_parse()` to embed a nested payload/meta expression. It exports no new object, but it relies on `nft_meta_inner_eval()` and payload inner ops from nearby nf_tables code.

## Risks
Inner parsing depends on correct `pkt->inneroff` and tunnel header size. Cached per-CPU context is keyed by skb pointer and type, so stale cache avoidance is critical. IPv6 extension parsing and fragmentation determine whether inner transport header data is valid. Only payload and meta are supported nested expressions, and accepting others would be unsafe because eval is manually dispatched.

## Test/build signals
Tests should cover GRE, UDP tunnels, Geneve option length, inner Ethernet/VLAN/IP/IPv6 layouts, transport header availability under fragments, nested payload expressions, nested meta protocol/l4proto expressions, and repeated inner expressions sharing cached context.
