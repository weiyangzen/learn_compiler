# Research: sources/linux/net/xfrm/xfrm_interface_core.c

## Purpose
`xfrm_interface_core.c` implements the `xfrm` virtual netdevice. It routes packets through XFRM policies/states selected by `if_id`, supports collect-metadata operation, registers protocol/tunnel handlers, and exposes rtnetlink and lightweight tunnel integration.

## Important APIs/data structures
- `struct xfrmi_net` stores per-net hash buckets of `struct xfrm_if` and one collect-metadata device.
- `xfrmi_link_ops` defines the rtnetlink kind `xfrm`.
- `xfrmi_netdev_ops` provides device init, uninit, transmit, stats, and iflink operations.
- `xfrmi_encap_ops` implements `LWTUNNEL_ENCAP_XFRM` metadata.
- Protocol handler structures register ESP/AH/IPComp and IPIP/IPV6 tunnel receive callbacks for IPv4 and IPv6.
- `xfrm_if_cb` exposes `xfrmi_decode_session()` to the XFRM core.

## Control flow
Newlink parses `IFLA_XFRM_LINK`, `IFLA_XFRM_IF_ID`, and collect-metadata flags, validates uniqueness, initializes `struct xfrm_if`, registers the netdevice, and links it into per-net storage. Transmit decodes the flow, performs route lookup if no dst exists, calls `xfrm_lookup_with_ifid()`, validates the returned state and MTU, scrubs skb metadata, switches to the underlying device, and calls `dst_output()`. Receive callbacks find the interface by state `if_id`, switch `skb->dev`, optionally attach metadata dst for collect-metadata, scrub cross-netns state, and account rx stats.

## Dependencies
The file depends on rtnetlink, per-net generic storage, GRO cells, XFRM policy/state lookup, IPv4/IPv6 routing, tunnel protocol registration, lightweight tunnels, metadata dst, netfilter reset helpers, and optional BPF kfunc registration.

## Integration points
It integrates with `ip link add type xfrm`, XFRM state/policy `if_id`, route lightweight tunnel encap, protocol receive handlers, PMTU/redirect error handling, and collect-metadata BPF helpers. Module init registers pernet operations, IPv4/IPv6 protocol handlers, rtnetlink link ops, BPF helpers, LWT encap ops, and XFRM interface callbacks.

## Risks
Routing loops are possible if the resolved output device is the XFRM device itself and are explicitly detected. Cross-netns scrubbing must clear marks, secpath, conntrack, and ownership correctly. Collect-metadata devices require exactly one per netns and must preserve original dst references. Error handlers must only update PMTU/redirects for states that map to an XFRM interface.

## Test/build signals
Build with `CONFIG_XFRM_INTERFACE` and IPv6. Runtime signals include `ip link add ... type xfrm if_id N`, transmit selecting matching XFRM states, receive packets appearing on the xfrm netdevice, collect-metadata link behavior, PMTU error propagation, module unload cleanup, and protocol/tunnel handler registration failures unwinding cleanly.
