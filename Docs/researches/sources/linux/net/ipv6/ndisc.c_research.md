# Research: sources/linux/net/ipv6/ndisc.c

## Purpose
`ndisc.c` implements IPv6 Neighbor Discovery. It owns the IPv6 neighbor table, creates and sends Neighbor Solicitation, Neighbor Advertisement, Router Solicitation, Router Advertisement handling, Redirect handling, option parsing, proxy neighbor support, sysctl integration, and netdevice lifecycle behavior.

## Important APIs/Data Structures
Key exported or externally used APIs include `ndisc_parse_options`, `ndisc_mc_map`, `ndisc_send_skb`, `ndisc_send_na`, `ndisc_ns_create`, `ndisc_send_ns`, `ndisc_send_rs`, `ndisc_update`, `ndisc_send_redirect`, `ndisc_rcv`, `ndisc_ifinfo_sysctl_change`, `ndisc_init`, `ndisc_late_init`, `ndisc_cleanup`, and `ndisc_late_cleanup`. Important data structures include global `nd_tbl`, `struct neigh_ops` variants (`ndisc_generic_ops`, `ndisc_hh_ops`, `ndisc_direct_ops`), `struct ndisc_options`, `struct neighbour`, `struct pneigh_entry`, `struct inet6_dev`, and ICMPv6 ND message structures.

## Control Flow
Initialization registers the neighbor table and per-net proc/sysctl state, while late init registers a netdevice notifier. Sending paths allocate an ND skb, build IPv6 and ICMPv6 headers, append link-layer options as allowed, compute checksums, and route/output the packet. Receive flow enters `ndisc_rcv`, suppresses fragmented ND, validates hop limit/code/length, then dispatches to NS, NA, RS, RA, or Redirect handlers. NS handling validates target/source rules, handles tentative address and proxy cases, updates neighbor entries, and may send NA. NA handling validates destination and target, updates neighbor cache state, and handles routers. RA handling validates router source/hop-limit, parses options, updates default-router/prefix/MTU/reachable/retrans timers, may send user options through netlink, and integrates route information when enabled. Redirect handling validates router origin and target/destination, parses target link-layer information, and updates routes/neighbors.

## Dependencies
Dependencies include IPv6 routing, addrconf, ICMPv6, neighbor table infrastructure, netlink notifications, sysctl, rtnetlink, procfs, netfilter IPv6 hooks, SNMP counters, jhash, and optional config blocks for route information, router preference, optimistic DAD, and ND node type.

## Integration Points
The file is central to IPv6 address configuration and routing. It integrates with addrconf for prefixes, default routers, autoconfiguration flags, MTU, and per-interface ND parameters; with the neighbor subsystem through `nd_tbl`; with proxy neighbor machinery through `pndisc_*`; with netdevice events to flush or update neighbor state; and with userspace via sysctls and netlink-delivered RA user options.

## Risks
ND is security-sensitive and exposed to untrusted L2 traffic. Validation of hop limit, link-local sources, option lengths, fragmented packets, and redirect constraints is critical. RA processing can alter routes, prefixes, MTU, and timers, so config gates and sysctl policy must be respected. Neighbor state updates are concurrency-sensitive and must coordinate with RCU, reference counts, and device teardown.

## Test/Build Signals
Build signals include successful compilation across optional `CONFIG_SYSCTL`, `CONFIG_IPV6_ROUTE_INFO`, `CONFIG_IPV6_ROUTER_PREF`, `CONFIG_IPV6_OPTIMISTIC_DAD`, and `CONFIG_IPV6_NDISC_NODETYPE` paths. Runtime signals include neighbor cache entries for NS/NA, router and prefix updates from RA, redirect route updates, sysctl changes applying to `inet6_dev`, and drop reasons from malformed ND packets.
