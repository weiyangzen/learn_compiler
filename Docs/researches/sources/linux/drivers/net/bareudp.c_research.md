# Research: sources/linux/drivers/net/bareudp.c

## Purpose
Virtual netdevice driver for Bare UDP tunnels, carrying payloads such as MPLS, NSH-like EtherTypes, IPv4, and IPv6 directly inside UDP without an additional tunnel header. It implements rtnetlink device creation, per-netns device tracking, UDP socket ownership, RX decapsulation, TX encapsulation, metadata destination fill, and cleanup.

## Important APIs/data structures
Primary data structures are `struct bareudp_net`, `struct bareudp_conf`, and per-device `struct bareudp_dev`. Key callbacks are `bareudp_udp_encap_recv()`, `bareudp_open()`, `bareudp_stop()`, `bareudp_xmit()`, `bareudp_fill_metadata_dst()`, `bareudp_newlink()`, `bareudp_dellink()`, `bareudp_fill_info()`, `bareudp_init_net()`, and `bareudp_exit_rtnl_net()`. Netdev operations are collected in `bareudp_netdev_ops`; rtnetlink operations are in `bareudp_link_ops`. Netlink attributes include port, ethertype, source port minimum, and multiproto mode.

## Control flow
Module init registers per-netns state and the rtnl link kind `bareudp`. Newlink parses attributes into `bareudp_conf`, rejects duplicate UDP ports within the namespace, validates multiproto mode, registers the netdevice, and adds it to the namespace list. Opening the device creates a UDP socket, configures it as an encapsulation socket, and stores it with RCU. RX enters through the UDP tunnel callback, infers address family, chooses inner protocol from configured ethertype and multiproto rules, pulls the UDP header, attaches tunnel metadata, resets headers, performs ECN decapsulation, and hands the packet to GRO cells. TX validates skb protocol and tunnel metadata, selects IPv4 or IPv6 encapsulation, resolves a route, handles PMTU and offloads, pushes UDP/IP tunnel headers, and transmits. Stop clears the RCU socket pointer, synchronizes, and releases the UDP tunnel socket.

## Dependencies
The file depends on netdevice, rtnetlink, per-net namespace operations, UDP tunnel helpers, IP tunnel metadata, IPv4/IPv6 tunnel routing, GRO cells, ECN helpers, dynamic device stats, and `net/bareudp.h` attribute definitions. IPv6 behavior is guarded with `ipv6_mod_enabled()`.

## Integration points
Users create devices through rtnetlink kind `bareudp` (`MODULE_ALIAS_RTNL_LINK("bareudp")`). The data plane integrates with UDP tunnel sockets via `setup_udp_tunnel_sock()`, with metadata-based tunnel routing via `skb_tunnel_info()`, with GRO via `gro_cells`, and with per-net cleanup via `exit_rtnl`. `ndo_fill_metadata_dst` lets upper tunnel consumers prefill source/destination port and source address metadata.

## Risks
Only one bareudp device may use a UDP port per net namespace, but lookup checks only the port, not ethertype. Multiproto mode is restricted to IPv4 and unicast MPLS; invalid combinations fail newlink. RX protocol inference depends on inner IP version bits or outer destination multicast state for MPLS. Socket lifetime is RCU-protected and requires `synchronize_net()` before release. TX requires metadata mode; missing or mismatched metadata drops the skb and increments error stats.

## Test/build signals
Build signals include `late_initcall(bareudp_init_module)`, `module_exit(bareudp_cleanup_module)`, `MODULE_ALIAS_RTNL_LINK("bareudp")`, `MODULE_LICENSE("GPL")`, and rtnl link registration. Runtime validation signals are successful pernet registration, rtnl link registration, netlink attribute parsing, UDP socket creation, route lookup, GRO cell initialization, and device stats changes on drops or successful RX/TX. There are no in-file tests.
