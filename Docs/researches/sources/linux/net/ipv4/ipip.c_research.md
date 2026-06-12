# Research: sources/linux/net/ipv4/ipip.c

## Purpose
`ipip.c` implements the IPv4 IP-in-IP tunnel frontend, with optional MPLS-over-IPv4 support. It registers the `ipip` rtnetlink kind, creates the `tunl0` fallback device per namespace, receives IPIP/MPLS tunnel packets through XFRM tunnel hooks, transmits IPv4/MPLS payloads through the common tunnel library, and handles ICMP PMTU/redirect feedback.

## Important APIs and Data Structures
- Data path helpers: `ipip_tunnel_rcv()`, `ipip_rcv()`, optional `mplsip_rcv()`, and `ipip_tunnel_xmit()`.
- Error/control helpers: `ipip_err()`, `ipip_tunnel_ctl()`, `ipip_tunnel_validate()`, `ipip_netlink_parms()`, `ipip_fill_forward_path()`, and `ipip_fill_info()`.
- Lifecycle/registration: `ipip_tunnel_setup()`, `ipip_tunnel_init()`, `ipip_newlink()`, `ipip_changelink()`, `ipip_init_net()`, `ipip_exit_rtnl()`, `ipip_init()`, and `ipip_fini()`.
- Registration objects include `ipip_link_ops`, `ipip_handler`, optional `mplsip_handler`, and `ipip_net_ops`.
- Core structures include `struct ip_tunnel`, `struct ip_tunnel_net`, `struct tnl_ptk_info`, `struct ip_tunnel_parm_kern`, `struct ip_tunnel_encap`, and `struct metadata_dst`.

## Control Flow
Inbound packets reach `ipip_rcv()` or `mplsip_rcv()` via `xfrm4_tunnel_register()` handlers. `ipip_tunnel_rcv()` looks up a keyless tunnel by outer addresses and incoming ifindex, verifies configured protocol if set, checks XFRM inbound policy, pulls the outer header, optionally builds collect-metadata dst info, resets the MAC header, and delegates final decapsulation to `ip_tunnel_rcv()`.

Outbound packets enter `ipip_tunnel_xmit()` as netdevice traffic. The function validates the inner header, accepts IPv4 and optionally MPLS protocols, rejects protocol mismatch with configured tunnel params, prepares tunnel offload state, sets the inner IP protocol, and then uses `ip_md_tunnel_xmit()` for collect-metadata devices or `ip_tunnel_xmit()` for configured endpoint devices.

ICMP errors use `ipip_err()` to find the matching tunnel in the reverse direction. Frag-needed updates PMTU, redirects update route redirect state, and other relevant errors increment the tunnel error counter for later transmit link-failure signaling.

Netlink and ioctl paths normalize IPIP parameters: version 4, IHL 5, no keys, allowed protocols only, optional PMTUD/TTL/TOS/local/remote/link/encap/fwmask metadata, and collect-metadata restrictions on change.

## Dependencies
This file depends on common `ip_tunnel.c` helpers, `ip_tunnel_core.c` header ops/offload helpers, IPv4 routing and ICMP, XFRM tunnel registration, rtnetlink, pernet tunnel storage, optional MPLS, netdevice stats, and optional metadata/UDP encap attributes.

## Integration Points
- Userspace creates devices with `ip link add ... type ipip` and observes attributes through `IFLA_IPTUN_*`.
- Legacy tunnel ioctls delegate to common `ip_tunnel_ctl()` after IPIP-specific validation.
- XFRM tunnel hooks dispatch protocol 4 IPIP and optional MPLS-over-IP packets into this frontend.
- Common tunnel code supplies fallback `tunl0`, lookup tables, MTU/headroom, collect-metadata handling, and final encapsulation.
- `ndo_fill_forward_path` exposes tunnel forwarding path details to stacked netdevice offload code.

## Risks
- IPIP is keyless; lookup depends only on addresses, link, wildcard rules, collect-metadata, and fallback ordering.
- Protocol filtering must remain consistent across ioctl, rtnetlink validation, receive, and transmit.
- Collect-metadata mode must not be enabled through changelink on an existing configured device.
- ICMP feedback can be imprecise because real routers often include too little payload for exact tunnel relay; the code updates PMTU/redirect only when a tunnel can be found.
- Optional MPLS paths must remain compiled out cleanly when MPLS is disabled.

## Test/Build Signals
- Build with IPIP as built-in/module, XFRM tunnel support, rtnetlink, optional MPLS, and metadata encap attributes.
- Runtime tests should cover `tunl0` fallback, explicit local/remote tunnels, protocol mismatch drops, IPv4 inner transmit/receive, optional MPLS inner transmit/receive, collect-metadata transmit/receive, PMTU frag-needed handling, redirect handling, netns teardown, and link dump/create/change/delete.
- Module tests should verify registration unwind for pernet, XFRM handlers, optional MPLS handler, and rtnetlink ops.
