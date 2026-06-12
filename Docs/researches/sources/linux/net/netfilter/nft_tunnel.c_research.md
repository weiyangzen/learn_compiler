# Research: sources/linux/net/netfilter/nft_tunnel.c

## Purpose
`nft_tunnel.c` provides nftables support for reading tunnel metadata and for applying tunnel metadata objects on netdev paths. It can test tunnel path/id fields and create `metadata_dst` objects for IPv4 or IPv6 tunnel encapsulation.

## Important APIs/Data Structures
`struct nft_tunnel` stores a key, destination register, mode, and length for the `tunnel` expression. `struct nft_tunnel_obj` owns a `struct metadata_dst *md` and parsed tunnel options. Option parsing supports VXLAN GBP, ERSPAN v1/v2 metadata, and one or more Geneve options. Key state is stored in `struct ip_tunnel_info`.

## Control Flow
The get expression parses `NFTA_TUNNEL_KEY`, `NFTA_TUNNEL_DREG`, and optional mode, then stores either a boolean path result or a tunnel id into nft registers from `skb_tunnel_info()`. Object init requires a tunnel id and IPv4 or IPv6 endpoint data, sets base tunnel flags, optional ports, TOS, TTL, flags, and protocol options, then allocates `metadata_dst`. Object eval drops any existing dst, takes a reference to the metadata dst, and attaches it to the skb. Dump paths serialize IP, ports, flags, TOS/TTL, and protocol options.

## Dependencies
The file depends on nf_tables, dst metadata, IP tunnel metadata, VXLAN, ERSPAN, Geneve, and optional dst cache support. It is scoped to `NFPROTO_NETDEV`.

## Integration Points
The module registers the `tunnel` nft expression and `NFT_OBJECT_TUNNEL` object type. It integrates with netdev nft chains and with later tunnel output code through `skb_dst_set()` carrying `METADATA_IP_TUNNEL`.

## Risks
Nested option validation is subtle: VXLAN/ERSPAN are exclusive, Geneve options can repeat, and option length must not exceed `IP_TUNNEL_OPTS_MAX`. Object dump always tries to emit options, so zero-option objects depend on empty option serialization being acceptable. Metadata dst lifetime is central to safe skb attachment.

## Test/Build Signals
Build with VXLAN, ERSPAN, Geneve, IPv6, and dst cache variants. Test nft get of path and id in RX/TX modes, object create/dump/delete for IPv4 and IPv6, invalid nested options, Geneve alignment, and packet forwarding through a netdev tunnel action.
