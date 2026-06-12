# Research: sources/linux/drivers/net/geneve.c

## Purpose
`geneve.c` implements the Linux rtnetlink tunnel netdevice for GENEVE encapsulated traffic. It creates per-netns GENEVE devices, owns UDP tunnel sockets for IPv4/IPv6 endpoints, decapsulates received GENEVE packets into the normal network stack, encapsulates transmitted skbs with GENEVE/UDP/IP headers, and exposes a fallback metadata-collecting device constructor for users such as Open vSwitch through `geneve_dev_create_fb()`.

## Important APIs/data structures
- `struct geneve_dev` is the private netdev state: per-device VNI hash nodes, optional IPv4/IPv6 socket pointers, `gro_cells`, and `struct geneve_config`.
- `struct geneve_config` stores tunnel mode: `collect_md`, IPv6 checksum policy, TTL inheritance, DF policy, source-port range, GRO hint mode, inner protocol inheritance, and the embedded `struct ip_tunnel_info`.
- `struct geneve_sock` wraps a UDP socket, refcount, collect-metadata/GRO-hint flags, and a `vni_list[]` hash table keyed by 24-bit VNI.
- Receive path APIs include `geneve_udp_encap_recv()`, `geneve_lookup_skb()`, `geneve_rx()`, and GRO callbacks `geneve_gro_receive()` / `geneve_gro_complete()`.
- Transmit path APIs include `geneve_xmit()`, `geneve_xmit_skb()`, `geneve6_xmit_skb()`, `geneve_build_skb()`, and `geneve_fill_metadata_dst()`.
- Rtnetlink integration is via `geneve_link_ops`; netdev operations are in `geneve_netdev_ops`.
- `geneve_dev_create_fb()` is exported with `EXPORT_SYMBOL_GPL()` and creates a collect-metadata fallback device.

## Control flow
Module initialization registers per-netns state, a netdevice notifier, and the rtnetlink kind `"geneve"`. New links parse netlink attributes in `geneve_nl2info()`, validate immutable fields and address families, then call `geneve_configure()` to reject duplicate fixed tunnels or conflicting collect-metadata listeners on the same UDP port before registering the netdev.

Opening a device creates or reuses per-netns UDP tunnel sockets through `geneve_sock_add()`. Each socket is configured with UDP tunnel callbacks and has devices inserted into a VNI hash table. Receive packets enter `geneve_udp_encap_recv()`, which validates base headers/version, resolves the target device by source address and VNI unless collect-metadata mode is active, pulls the outer headers, optionally processes a GRO hint, and calls `geneve_rx()`. `geneve_rx()` builds tunnel metadata when needed, rejects unsupported critical options for fixed tunnels, restores the inner protocol, performs ECN decapsulation, and submits via `gro_cells_receive()` or `netif_rx()`.

Transmit starts at `geneve_xmit()`. Fixed devices use the stored `cfg.info`; collect-metadata devices require skb tunnel metadata. IPv4 and IPv6 transmit helpers resolve routes, choose UDP source ports, handle PMTU/EMSGSIZE feedback, apply ECN/TTL/DF policy, build the GENEVE header and optional GRO hint option, then call the UDP tunnel xmit helper. `geneve_changelink()` permits only supported mutable fields and quiesces RCU socket pointers while replacing config.

## Dependencies
The file depends on kernel tunnel, netdevice, rtnetlink, UDP tunnel, GRO, dst metadata, IPv4/IPv6 routing, ECN, and netns generic infrastructure. IPv6-specific lookup, transmit, and netlink handling are guarded by `CONFIG_IPV6`. Hardware UDP tunnel offload notifications are pushed through `NETDEV_UDP_TUNNEL_PUSH_INFO` and `NETDEV_UDP_TUNNEL_DROP_INFO`.

## Integration points
Userspace creates and configures devices with rtnetlink `IFLA_GENEVE_*` attributes. Other kernel subsystems can request collect-metadata fallback devices via `geneve_dev_create_fb()`. UDP tunnel core calls the registered socket receive, GRO, completion, and error-lookup callbacks. Network devices interested in tunnel port offload receive current GENEVE UDP ports through the notifier path.

## Risks
The receive path trusts untrusted tunnel options only after length and hint validation; GRO hint handling is a sensitive area because it rewrites nested GSO/checksum state. Socket/device state is RCU-protected and also constrained by RTNL; missing synchronization around socket quiesce, refcounting, or `sk_user_data` would create use-after-free or packet delivery to stale devices. Netlink immutability rules are important because VNI, port, address family, collect-metadata mode, checksum policy, inner protocol inheritance, and GRO hint mode are tied to socket membership and hash placement. PMTU handling feeds packets back locally on EMSGSIZE and must preserve metadata correctly.

## Test/build signals
Build coverage requires the GENEVE module and, for IPv6 paths, `CONFIG_IPV6`. Compile-time signals include rtnetlink registration, exported fallback creation, UDP tunnel offload callbacks, and conditional IPv6 branches. Runtime validation signals include creating fixed and collect-metadata GENEVE links, exercising IPv4 and IPv6 encapsulation/decapsulation, checking duplicate-device rejection, port offload notification behavior, ECN error logging via `log_ecn_error`, PMTU errors, and GRO/GSO behavior with and without `IFLA_GENEVE_GRO_HINT`.
