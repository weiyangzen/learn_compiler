# Research: sources/linux/include/net/dst_metadata.h

## Purpose
`dst_metadata.h` defines metadata destinations: `dst_entry` wrappers used to attach tunnel, hardware port mux, MACsec, or XFRM metadata to sk_buffs.

## Important APIs/data structures
Important types include `enum metadata_type`, `struct hw_port_info`, `macsec_info`, `xfrm_md_info`, and `struct metadata_dst`. Helpers include `skb_metadata_dst`, `skb_tunnel_info`, `lwt_xfrm_info`, `skb_xfrm_md_info`, `skb_valid_dst`, `skb_metadata_dst_cmp`, metadata allocation/free APIs, `tun_rx_dst`, `tun_dst_unclone`, `skb_tunnel_info_unclone`, IPv4 `__ip_tun_set_dst`/`ip_tun_rx_dst`, and IPv6 `__ipv6_tun_set_dst`/`ipv6_tun_rx_dst`.

## Control flow
Receive or tunnel code allocates a metadata dst, fills tunnel or other metadata, and attaches it to an skb as a destination with `DST_METADATA`. Consumers detect metadata dsts before treating skb dst as a route. Tunnel unclone replaces shared metadata with a new allocation and reinitializes dst cache when needed.

## Dependencies
It depends on skbuff, IP headers, IP tunnel info, MACsec SCI types, `dst.h`, lwtunnel state, IPv6 helpers, and optional `CONFIG_DST_CACHE`.

## Integration points
It integrates tunnel receive metadata, lightweight tunnel encapsulation, XFRM interface metadata, MACsec metadata, and skb dst handling.

## Risks
Metadata dsts are not valid routing dsts; callers must use `skb_valid_dst` or type checks. `skb_metadata_dst_cmp` compares variable-length tunnel options, so option length must be valid. Unclone can fail with allocation or dst-cache initialization errors.

## Test/build signals
Build signals include tunnel, lwtunnel, MACsec, XFRM, and dst-cache users. Runtime validation should cover IPv4/IPv6 tunnel metadata creation, shared metadata unclone, metadata comparison, and route-vs-metadata dst checks.
