# Research: sources/linux/net/ipv4/ip_vti.c

## Purpose
`ip_vti.c` implements IPv4 Virtual Tunnel Interface devices for IPsec. It binds XFRM ESP/AH/IPComp processing to tunnel netdevices, uses tunnel keys as policy marks, provides transmit routing through XFRM lookup, receives protected packets through XFRM callbacks, and exposes `vti` rtnetlink and legacy tunnel controls.

## Important APIs and Data Structures
- Receive path helpers: `vti_input()`, `vti_input_proto()`, `vti_rcv()`, `vti_rcv_proto()`, `vti_rcv_cb()`, and optional `vti_rcv_tunnel()`.
- Transmit path helpers: `vti_tunnel_xmit()`, `vti_xmit()`, and `vti_state_check()`.
- Error/control helpers: `vti4_err()`, `vti_tunnel_ctl()`, `vti_netlink_parms()`, `vti_newlink()`, `vti_changelink()`, and `vti_fill_info()`.
- Registration objects: `vti_esp4_protocol`, `vti_ah4_protocol`, `vti_ipcomp4_protocol`, optional `vti_ipip_handler` / `vti_ipip6_handler`, `vti_net_ops`, and `vti_link_ops`.
- Core structures include `struct ip_tunnel`, `struct ip_tunnel_net`, `struct flowi`, `struct xfrm_state`, `struct xfrm4_protocol`, and `struct xfrm_tunnel`.

## Control Flow
Inbound ESP/AH/IPComp packets arrive through registered XFRM protocol handlers. `vti_input()` looks up a matching VTI tunnel using outer source/destination and device index, stores the tunnel in `XFRM_TUNNEL_SKB_CB`, optionally switches `skb->dev`, and calls `xfrm_input()`. After transform processing, `vti_rcv_cb()` validates the tunnel, handles errors, determines the inner family, temporarily sets `skb->mark` to the tunnel input key for inbound policy checking, scrubs the packet, assigns the VTI device, updates stats, and returns the decapsulated skb to XFRM.

Outbound packets enter `vti_tunnel_xmit()`, decode an IPv4 or IPv6 flow from the skb, override `flowi_mark` with the tunnel output key, and call `vti_xmit()`. `vti_xmit()` ensures a route exists, runs `xfrm_lookup_route()`, validates that the selected XFRM state is tunnel-mode AF_INET and matches the configured endpoints, handles MTU/packet-too-big feedback, scrubs the skb, attaches the XFRM route, and emits through `dst_output()`.

Control paths parse rtnetlink or ioctl parameters into `struct ip_tunnel_parm_kern`, force VTI semantics, map legacy GRE key flags to VTI input/output keys, and reuse common `ip_tunnel_*` lifecycle helpers.

## Dependencies
This file depends on the common tunnel library, XFRM state/policy/protocol registration, IPv4 and optional IPv6 routing, ICMP/ICMPv6 PMTU feedback, rtnetlink, per-net tunnel storage, and tunnel header ops.

## Integration Points
- XFRM calls the registered ESP, AH, IPComp, and optional IPIP tunnel handlers.
- `ip_tunnel.c` supplies lookup, netdevice lifecycle, MTU, ioctl, and pernet fallback device management.
- Userspace creates and changes devices via the `vti` rtnetlink kind and reads/writes `IFLA_VTI_*` attributes.
- XFRM policy selection integrates through tunnel keys used as marks on inbound and outbound paths.

## Risks
- VTI functionality depends on matching XFRM tunnel-mode states; `vti_state_check()` rejects missing, transport-mode, wrong-family, or endpoint-mismatched states.
- The temporary inbound mark override must be restored after policy checking to avoid leaking policy key state.
- PMTU handling differs for IPv4 DF and IPv6 minimum MTU, and must send the correct ICMP feedback before dropping.
- Registration unwind in `vti_init()` has multiple protocol and tunnel handlers; cleanup order must mirror setup.
- Legacy ioctl flag compatibility returns `-EOVERFLOW` when flags cannot round-trip through old GRE-key encoding.

## Test/Build Signals
- Build with XFRM, IPv4 ESP/AH/IPComp, optional `CONFIG_INET_XFRM_TUNNEL`, and IPv6 enabled.
- Runtime tests should create `vti` devices, configure matching and mismatching XFRM states, verify marks from `IFLA_VTI_IKEY/OKEY`, pass IPv4 and IPv6 inner traffic, observe PMTU errors, and confirm netns fallback `ip_vti0` creation/removal.
- Error tests should inject ICMP frag-needed/redirect for ESP/AH/IPComp and verify `ipv4_update_pmtu()` or `ipv4_redirect()` is reached only when the relevant XFRM state exists.
