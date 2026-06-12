# Research: sources/linux/include/net/ip_tunnels.h

## Purpose
This header defines common IPv4 and generic IP tunnel state, metadata, flags, encapsulation operations, packet preparation, transmit, receive, PMTU, and stats helpers used by tunnel netdevices and lightweight tunnel users.

## Important APIs and Data Structures
- `struct ip_tunnel_key`, `struct ip_tunnel_info`, and `struct ip_tunnel_encap` describe tunnel metadata, endpoint addresses, flags, flow labels, ports, encapsulation type, and optional dst cache/options.
- `struct ip_tunnel_parm_kern`, `struct ip_tunnel`, `struct tnl_ptk_info`, and `struct ip_tunnel_net` model configured tunnels, live netdevice state, received tunnel packet metadata, and per-net tunnel lists.
- Bitmap helper macros operate on extended tunnel flags and convert to/from legacy `__be16` flag form.
- APIs cover tunnel initialization, netns setup/teardown, lookup, receive, transmit, MTU changes, netlink parameter parsing, encap op registration, header pulling, metadata replies, PMTU checks, offload handling, and stats.
- Inline helpers initialize flow keys, tunnel keys, option bits, encap headers, protocol pulling, ECN/DS field/flowlabel/TTL inheritance, headroom adjustment, and metadata accounting.

## Control Flow
Tunnel devices are initialized with common netdevice setup, registered in a per-net hash, and looked up by link, flags, endpoints, and key. Transmit builds a flow, resolves a route, applies optional encap ops, handles offloads and PMTU, then calls `iptunnel_xmit` or metadata transmit. Receive validates/pulls the outer header, prepares inner protocol state, and passes packets to tunnel users or GRO.

## Dependencies
The header depends on tunnel UAPI, netdevice/skbuff/socket/types, u64 stats, bitops, DS field and ECN helpers, flow/lwtunnel/dst cache, rtnetlink, netdev lock classes, and optional IPv6 route headers. `CONFIG_INET` gates most operational APIs.

## Integration Points
It is shared by GRE, SIT, IPIP, metadata tunnels, lwtunnel, FOU/GUE encapsulation modules, XFRM/IPsec-adjacent tunnel users, XDP/offload paths, and device statistics. IPv6 support plugs in for protocol parsing and IPv6 inner metadata.

## Risks
Flag conversion between extended bitmaps and legacy `__be16` can lose unsupported bits unless checked with `ip_tunnel_flags_is_be16_compat`. Headroom is capped to prevent skb header offset overflow. DMA/offload and GSO state must be cleared correctly when decapsulating. Encapsulation op lookup is RCU protected and invalid type handling returns errors.

## Test and Build Signals
Build with `CONFIG_INET`, IPv6 enabled/disabled, `CONFIG_DST_CACHE`, and SIT 6rd options. Runtime signals include tunnel create/change/delete, metadata tunnel transmit, receive header pull, encap op registration, PMTU checks, GSO/offload clearing, stats accounting, and VLAN/IP protocol preparation.
