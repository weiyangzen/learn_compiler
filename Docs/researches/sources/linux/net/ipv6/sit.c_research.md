# Research: sources/linux/net/ipv6/sit.c

## Purpose

`sit.c` implements the SIT tunnel netdevice driver for IPv6, IPv4, and optionally MPLS over IPv4. It supports fallback `sit0`, configured point-to-point and wildcard tunnels, 6to4/6rd destination derivation, ISATAP PRL handling, ioctl and rtnetlink configuration, XFRM tunnel receive registration, and per-network-namespace tunnel tables.

## Important APIs/Data Structures

- `struct sit_net` stores four tunnel hash tables keyed by remote/local IPv4 address priority and the namespace fallback tunnel device.
- `struct ip_tunnel` is the per-device private state containing tunnel parameters, 6rd data, PRL list, destination cache, encapsulation settings, stats, and netns pointer.
- `ipip6_tunnel_lookup()`, `ipip6_tunnel_locate()`, `ipip6_tunnel_link()`, and `ipip6_tunnel_unlink()` manage tunnel selection and hash-table membership.
- PRL helpers `ipip6_tunnel_get_prl()`, `ipip6_tunnel_add_prl()`, `ipip6_tunnel_del_prl()`, and `isatap_chksrc()` support ISATAP router lists.
- Receive handlers include `ipip6_rcv()` for IPv6-in-IPv4 SIT, `ipip_rcv()` for IPv4-in-IPv4 through SIT infrastructure, and optional `mplsip_rcv()`.
- Transmit handlers include `ipip6_tunnel_xmit()` for IPv6 payloads and `sit_tunnel_xmit__()` for IPv4/MPLS payloads.
- `sit_link_ops`, `ipip6_netdev_ops`, `sit_net_ops`, and `xfrm_tunnel` handlers register the rtnetlink kind, netdevice operations, pernet state, and XFRM receive hooks.

## Control Flow

Per-network initialization in `sit_init_net()` sets the hash table layout and, when fallback tunnels are enabled, allocates and registers `sit0`, initializes IPv4 protocol defaults, and inserts it as the wildcard tunnel. Module initialization registers pernet state, XFRM tunnel handlers for AF_INET6 and AF_INET, optional MPLS, then registers the rtnetlink `"sit"` link kind.

Tunnel creation through ioctl or rtnetlink validates IPv4 header fields and supported inner protocol, allocates or receives a netdevice, stores tunnel parameters, initializes destination cache and headroom/MTU, clones 6rd defaults from `sit0`, registers the device, and links it into the correct remote/local hash bucket. Changes unlink the tunnel, synchronize RCU readers, update addresses, protocol parameters, link and fwmark, rebind MTU/headroom, reset the destination cache, and notify netdev state changes.

Receive dispatch enters via XFRM tunnel handlers. `ipip6_rcv()` finds a matching tunnel by outer source/destination, verifies configured protocol, rewrites skb device/header context, rejects ISATAP or 6rd spoofed packets with `packet_is_spoofed()`, pulls the IPv4 outer header, decapsulates ECN, updates tunnel rx stats, and injects the inner IPv6 skb with `netif_rx()`. `sit_tunnel_rcv()` handles IPv4/MPLS payloads using `ip_tunnel_rcv()` after policy check and outer-header pull.

Transmit from `sit_tunnel_xmit()` switches on skb protocol. IPv6 payloads go through `ipip6_tunnel_xmit()`, which derives the outer IPv4 destination from configured remote, ISATAP neighbor, 6rd/6to4 embedded address, or IPv4-compatible nexthop. It resolves/caches an IPv4 route, prevents loops, handles GSO/offloads, enforces PMTU/DF behavior and ICMPv6 Packet Too Big generation, allocates headroom if needed, encapsulates ECN and optional tunnel metadata, and calls `iptunnel_xmit()`. IPv4/MPLS payloads use `ip_tunnel_xmit()` with the selected inner protocol.

ICMP errors reach `ipip6_err()`, which maps outer IPv4 ICMP to tunnel state, updates IPv4 PMTU or redirect cache where appropriate, optionally generates IPv6 unreachable errors, and tracks transient tunnel errors. Netlink dump/fill functions expose tunnel attributes including link, local, remote, TTL, TOS, PMTU discovery, protocol, flags, encapsulation ports, fwmark, and optional 6rd attributes.

## Dependencies

The file depends on IPv4 routing and ICMP, IPv6 address and neighbor helpers, IP tunnel common code, XFRM tunnel registration, rtnetlink, netdevice lifetime and stats APIs, pernet generic storage, RCU, user-copy ioctl handling, optional MPLS, optional 6rd, ECN/DSCP helpers, and namespace capability checks.

## Integration Points

SIT devices are created by `ip link add type sit` or legacy tunnel ioctls. XFRM tunnel registration lets protocol 41, IPIP, and optional MPLS packets be offered to this driver before upstream handling. IPv6 neighbor resolution and route output feed automatic outer destination discovery. The PRL and ISATAP paths integrate with IPv6 neighbor discovery node type classification. Fallback `sit0` provides wildcard receive behavior per namespace.

## Risks

Tunnel lookup and update are RCU-sensitive; updates must unlink and synchronize before mutating keys. Spoofing checks for 6rd/6to4 and ISATAP are security-relevant and must stay aligned with address derivation logic. PMTU handling mixes IPv4 outer MTU with IPv6 minimum MTU and DF rules; mistakes can black-hole traffic or fail to notify inner IPv6 senders. PRL ioctl paths copy variable user data and allocate conditionally based on privilege. Fallback tunnel cleanup must handle devices moved across namespaces without unregistering twice. ECN error handling can drop traffic when corruption is severe.

## Test/Build Signals

Build with `CONFIG_IPV6_SIT_6RD` enabled and disabled, and with optional MPLS support. Runtime signals include creating/changing/deleting SIT links through rtnetlink and ioctl, receiving through wildcard and exact tunnels, IPv6 over IPv4 transmit with configured remote, 6to4/6rd derived remote, and ISATAP neighbor-derived remote, PMTU updates from ICMP Fragment Needed, redirect handling, PRL add/change/delete/get, namespace teardown, and spoofed 6rd/ISATAP packet rejection.
