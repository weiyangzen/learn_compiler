# Research: sources/linux/net/ipv6/mcast.c

## Purpose
`mcast.c` implements IPv6 multicast listener management for sockets and devices. It covers socket-level group joins/leaves and source filters, device-level multicast membership, MLDv1/MLDv2 query/report processing, report generation, delayed work scheduling, `/proc` visibility, per-net control sockets, and netdevice lifecycle hooks.

## Important APIs/Data Structures
Public entry points include `ipv6_sock_mc_join`, `ipv6_sock_mc_join_ssm`, `ipv6_sock_mc_drop`, `ipv6_sock_mc_close`, `ip6_mc_source`, `ip6_mc_msfilter`, `ip6_mc_msfget`, `inet6_mc_check`, `ipv6_dev_mc_inc`, `ipv6_dev_mc_dec`, `ipv6_chk_mcast_addr`, `igmp6_event_query`, `igmp6_event_report`, `ipv6_mc_dad_complete`, `ipv6_mc_down`, `ipv6_mc_up`, `ipv6_mc_init_dev`, and `ipv6_mc_destroy_dev`. Core data structures are `struct ipv6_mc_socklist` for per-socket memberships, `struct ifmcaddr6` for per-interface multicast groups, `struct ip6_sf_socklist` and `struct ip6_sf_list` for source filters, and `struct inet6_dev` fields such as `mc_list`, tomb lists, work items, queues, and MLD parameters.

## Control Flow
Socket joins resolve the device, allocate or reuse per-interface membership, attach socket state under the socket lock, and call device membership increment paths. Leaves remove socket state, update source filters, and decrement device membership. Device membership allocates `ifmcaddr6`, maps multicast addresses to link-layer filters, notifies addrconf, and schedules MLD join/leave work. Incoming MLD queries are queued and processed by workqueue handlers that parse v1/v2 query fields, update querier version and timers, mark source states, and schedule group or general responses. Report generation builds MLDv1 or MLDv2 packets, composes group records with include/exclude/source-change semantics, computes ICMPv6 checksums, routes through the per-net MLD control socket, and emits via netfilter-aware output.

## Dependencies
The file depends on IPv6 address configuration, `inet6_dev` lifetime rules, rtnl and per-device multicast lists, MLD protocol headers, ICMPv6 checksum and route helpers, netfilter IPv6 output hooks, procfs/seq_file, per-net control sockets, workqueues, RCU, mutexes, and socket locks.

## Integration Points
It integrates with IPv6 socket options for multicast membership and source filtering, addrconf device bring-up/tear-down, DAD completion, netdevice notifier events such as resume, `/proc/net/igmp6` and `/proc/net/mcfilter6`, and per-network namespace initialization through `igmp6_net_ops`. `igmp6_init` creates the MLD workqueue and per-net state, while `igmp6_late_init` registers the netdevice notifier.

## Risks
The code is concurrency-heavy: socket lists, RCU-protected group lists, per-device mutexes, delayed work, skb queues, and netdevice lifetime all interact. MLDv1/v2 compatibility state and source-filter transitions are subtle; incorrect state changes can send wrong change records or suppress reports. Workqueue cleanup during device teardown must cancel pending work and free queued skb data to avoid use-after-free. Report packet sizing must respect MTU and available skb room when building MLDv2 group records.

## Test/Build Signals
Build signals include successful IPv6 core compilation with procfs and netfilter conditionals. Runtime signals include joins appearing in `/proc/net/igmp6`, source filters in `/proc/net/mcfilter6`, MLD reports on join/leave/query events, correct behavior after DAD completion and device up/down, and stable cleanup when namespaces or devices are destroyed.
