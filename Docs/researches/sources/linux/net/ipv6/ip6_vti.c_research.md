# Research: sources/linux/net/ipv6/ip6_vti.c

## Purpose
This module implements IPv6 Virtual Tunnel Interface (`vti6`) devices for policy-based IPv6 IPsec/XFRM tunnel traffic. It binds virtual netdevices to IPv6 tunnel endpoint parameters and XFRM marks/keys, then routes inbound and outbound packets through XFRM state and policy checks.

## Important APIs/data structures
- `struct vti6_net` stores per-netns fallback and endpoint-hashed VTI tunnel lists.
- `vti6_tnl_lookup()`, `vti6_tnl_link()`, `vti6_tnl_unlink()`, and `vti6_locate()` manage RCU-visible tunnel lookup by remote/local IPv6 addresses.
- `vti6_input_proto()`, `vti6_rcv()`, and `vti6_rcv_cb()` connect ESP, AH, IPComp, and IPv6 tunnel receive paths to matching VTI devices.
- `vti6_tnl_xmit()` and `vti6_xmit()` decode inner flow, override marks with tunnel output key, run XFRM route lookup, validate XFRM tunnel state, and send through dst output.
- `vti6_err()` handles ICMPv6 PMTU and redirect errors for ESP/AH/IPComp states.
- `vti6_link_ops`, `vti6_netdev_ops`, and `xfrm6_protocol` handlers register the rtnetlink/netdevice/XFRM interfaces.

## Control flow
Module init registers per-net devices, XFRM protocol handlers for ESP/AH/IPComp, optional IPv6 tunnel handlers, and rtnetlink operations. Net namespaces receive a fallback `ip6_vti0`; configured devices are added through netlink or legacy ioctls and inserted in endpoint hash tables.

Inbound ESP/AH/IPComp traffic is matched to a VTI by outer IPv6 source/destination, checked against tunnel protocol and inbound policy, annotated in XFRM skb control blocks, and passed to `xfrm_input()`. After XFRM processing, `vti6_rcv_cb()` validates the inner family, temporarily applies the tunnel input key as skb mark for policy checking, scrubs cross-netns metadata, assigns the skb to the VTI device, and updates stats. Outbound traffic decodes IPv4 or IPv6 flow state, applies the tunnel output key as `flowi_mark`, performs XFRM route lookup, verifies tunnel-mode IPv6 XFRM state and endpoint match, enforces PMTU with ICMP errors, scrubs the skb, assigns the XFRM dst, and calls `dst_output()`.

## Dependencies
The module depends on IPv6 routing/address helpers, generic tunnel parameter structures from `ip6_tunnel.h`, XFRM state/policy/input/output APIs, ESP/AH/IPComp protocol headers, netdevice/rtnetlink, legacy tunnel ioctls, network namespaces, and shared helpers from `ip6_tunnel.c` such as `ip6_tnl_get_cap()`, `ip6_tnl_rcv_ctl()`, and `ip6_tnl_xmit_ctl()`.

## Integration points
Userspace creates and configures devices through `ip link add type vti6` attributes (`IFLA_VTI_*`) or legacy `SIOC* TUNNEL` commands. IPsec policy/state configuration must supply matching tunnel-mode IPv6 XFRM states and marks. The module registers high-priority XFRM protocol handlers so decapsulated packets can be associated with the correct virtual interface.

## Risks
Correctness depends on endpoint, mark/key, and XFRM state alignment; a route may exist but be rejected if the selected XFRM state is absent, not tunnel mode, wrong family, or has nonmatching addresses. Inbound policy checks temporarily rewrite skb marks and must restore them. PMTU handling differs for IPv4 and IPv6 inner packets. RCU/RTNL ordering protects tunnel lists during reconfiguration. Fallback devices and legacy ioctl behavior need care to avoid duplicate or conflicting tunnels.

## Test/build signals
Build with IPv6 XFRM, ESP, AH, IPComp, and optional `CONFIG_INET6_XFRM_TUNNEL`. Runtime tests should cover `ip6_vti0`, named VTI creation, netlink dump/change/delete, legacy ioctl paths, inbound ESP/AH/IPComp association, mark/key-based policies, outbound IPv4 and IPv6 inner packets, PMTU/redirect errors, no-matching-state failure, endpoint conflict rejection, netns teardown, and XFRM tunnel handler registration cleanup.
