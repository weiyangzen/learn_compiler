# Research: sources/linux/net/ipv4/ip_gre.c

## Purpose

`ip_gre.c` implements IPv4 GRE, gretap, and ERSPAN tunnel devices. It registers the GRE protocol receive/error handlers, decapsulates GRE/ERSPAN packets, transmits GRE headers in fixed and collect-metadata modes, handles tunnel ICMP errors and PMTU/redirect updates, validates and parses rtnetlink attributes, manages netdevice operations for gre/gretap/erspan, creates flow-based gretap fallback devices, and registers per-net tunnel namespaces.

## Important APIs/Data Structures

- Exported API is `gretap_fb_dev_create()`.
- Main receive/error hooks are `gre_rcv()`, `gre_err()`, `ipgre_rcv()`, `erspan_rcv()`, and `ipgre_err()`.
- Transmit functions are `ipgre_xmit()`, `gre_tap_xmit()`, `erspan_xmit()`, plus metadata paths `gre_fb_xmit()` and `erspan_fb_xmit()`.
- Link operations are `ipgre_link_ops`, `ipgre_tap_ops`, and `erspan_link_ops`; netdevice ops are `ipgre_netdev_ops`, `gre_tap_netdev_ops`, and `erspan_netdev_ops`.
- Key data structures include `struct ip_tunnel`, `struct ip_tunnel_net`, `struct tnl_ptk_info`, `struct ip_tunnel_info`, `struct metadata_dst`, ERSPAN metadata/header structs, and `struct ip_tunnel_parm_kern`.
- Module parameter `log_ecn_error` controls logging of corrupted ECN on receive.

## Control Flow

- `gre_rcv()` parses a GRE header, drops looped multicast output routes when broadcast GRE is enabled, dispatches ERSPAN packets to `erspan_rcv()`, dispatches other packets to `ipgre_rcv()`, and sends ICMP Port Unreachable if no tunnel accepts the packet.
- `__ipgre_rcv()` looks up a tunnel by input interface, flags, outer source/destination, and key, pulls the GRE/IP tunnel header, resets MAC header state for IPGRE or tap devices, optionally creates metadata destination state, and calls `ip_tunnel_rcv()`.
- `erspan_rcv()` distinguishes ERSPAN type I from type II/III by GRE header length, parses ERSPAN version and metadata, looks up ERSPAN tunnels, pulls ERSPAN headers, builds collect-metadata options when needed, and delivers the inner Ethernet frame.
- `gre_err()` parses GRE information from an ICMP error. Fragmentation-needed updates PMTU; redirect updates route redirect state; other errors are rate-counted on the matching tunnel by `ipgre_err()`.
- `ipgre_xmit()`, `gre_tap_xmit()`, and `erspan_xmit()` validate/pull inner headers, handle collect-metadata fallback when enabled, prepare headroom/offloads, build GRE/ERSPAN headers, and call `ip_tunnel_xmit()` or `ip_md_tunnel_xmit()`.
- Rtnetlink new/change paths parse encapsulation and GRE attributes, enforce incompatible combinations such as collect-metadata with non-none encap, configure PMTUDISC/ignore-DF, validate ERSPAN flags/session id/version fields, and call generic `ip_tunnel_newlink()`/`ip_tunnel_changelink()`.
- Module init registers three per-net tunnel families, adds the GRE protocol handler, registers rtnetlink link kinds, and unwinds in reverse order on error. Exit unregisters link ops, protocol, and per-net devices.

## Dependencies

- Depends heavily on generic IP tunnel helpers (`ip_tunnel_*`, `iptunnel_handle_offloads()`, metadata dst helpers), GRE header parsing/building helpers, ERSPAN helpers, IPv4 route/PMTU/redirect functions, netdevice/rtnetlink APIs, netfilter IPv4, XFRM, checksum/GSO support, multicast group helpers for broadcast GRE, and per-net generic storage.
- Optional IPv6 support is used to synthesize ICMPv6 unreachable for inner IPv6 packets in some error cases.

## Integration Points

- Registers a `struct gre_protocol` for `GREPROTO_CISCO` so IPv4 GRE packets enter `gre_rcv()` and ICMP errors enter `gre_err()`.
- Exposes rtnetlink kinds `gre`, `gretap`, and `erspan`, plus default per-net devices `gretap0` and `erspan0`.
- Open vSwitch and other metadata tunnel users can call `gretap_fb_dev_create()` to create a collect-metadata gretap device with large MTU.
- Netdevice transmit paths integrate with qdisc/dev stats, GSO feature flags, and tunnel metadata fill hooks.

## Risks

- Header length and pull calculations differ across GRE, gretap, ERSPAN type I, and ERSPAN type II/III; off-by-one or stale pointer bugs can corrupt skb parsing after uncloning.
- Collect-metadata paths require consistent flags, tunnel id, options length, and ERSPAN option bit handling.
- PMTUDISC and ignore-DF are mutually constrained; accepting invalid combinations can create forwarding loops or blackholes.
- GRE sequence and checksum flags affect GSO feature support; feature updates in `ipgre_link_update()` must match tunnel header changes and MTU/headroom changes.
- Module init has many registration steps; unwind order must stay paired to avoid dangling protocol or rtnetlink registrations.

## Test/Build Signals

- Build coverage should include `CONFIG_NET_IPGRE`, optional `CONFIG_NET_IPGRE_BROADCAST`, IPv6, ERSPAN, tunnel metadata, and GSO/offload support.
- Runtime validation includes GRE IP tunnel, gretap Ethernet tunnel, ERSPAN v0/v1/v2, collect-metadata transmit/receive, ICMP PMTU update, ICMP redirect, invalid netlink attributes, MTU/headroom updates after flag changes, and module unload/reload.
- Useful signals are `tx_dropped`, RX dropped stats, tunnel `err_count`/`err_time`, rtnetlink `EMSGSIZE`/`EINVAL` failures, and packet traces showing correct GRE/ERSPAN headers.
