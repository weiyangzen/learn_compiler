# Research: sources/linux/net/ipv6/ip6mr.c

## Purpose
This file implements IPv6 multicast routing: multicast forwarding cache tables, virtual interfaces, PIM register support, multicast router socket controls, rtnetlink/proc reporting, per-net initialization, and packet forwarding for multicast routes.

## Important APIs/data structures
- `struct mr_table`, `struct vif_device`, `struct mfc6_cache`, `struct mfc6_cache_cmp_arg`, and `struct mr_mfc` store multicast routing tables, VIFs, and `(source, group)` forwarding entries.
- `ip6_mroute_setsockopt()`, `ip6_mroute_getsockopt()`, `ip6mr_ioctl()`, and `ip6mr_compat_ioctl()` expose BSD-style multicast-router control to raw ICMPv6 sockets.
- `mif6_add()`, `mif6_delete()`, `ip6mr_mfc_add()`, `ip6mr_mfc_delete()`, and `mroute_clean_tables()` maintain VIFs and MFC entries.
- `ip6_mr_input()` and `ip6_mr_output()` are packet entry points for forwarded and locally generated multicast traffic.
- `ip6mr_cache_unresolved()`, `ip6mr_cache_report()`, and `ip6mr_cache_resolve()` queue unresolved packets and notify routing daemons.
- Rtnetlink handlers `ip6mr_rtm_getroute()` and `ip6mr_rtm_dumproute()` export multicast routes.

## Control flow
Initialization creates the MFC slab cache, registers per-net multicast routing state, netdevice notifier, optional PIMv2 protocol handler, and rtnetlink route handlers. Each net namespace gets a multicast table or rules-backed table set, notifier ops, and optional `/proc/net/ip6_mr_vif` and `/proc/net/ip6_mr_cache`.

Userspace enables routing with `MRT6_INIT` on a raw ICMPv6 socket, adds VIFs, adds MFC entries, and optionally enables PIM/assert modes. Incoming multicast packets call `ip6_mr_input()`, select a multicast routing table via rules or default table, find an exact `(S,G)` or wildcard entry, or queue/report an unresolved entry to the routing daemon. Resolved packets are forwarded by cloning to selected VIFs, decrementing hop limit, running `NF_INET_FORWARD`, and updating per-VIF and per-cache counters. Local multicast output marked for multicast routing uses similar cache lookup and output forwarding before falling back to normal `ip6_output()`.

## Dependencies
The file depends on IPv6 route/output APIs, multicast route UAPI, raw IPv6 sockets, fib rules for multiple tables, rhashtable/rhltable, rtnetlink, procfs seq files, netdevice notifiers, ICMPv6/PIM protocol registration, netfilter IPv6 forward hooks, netconf notifications, and generic multicast routing helpers shared through `net/ipmr_base.c` style APIs.

## Integration points
`ip6_output.c` calls `mroute6_is_socket()` for multicast loopback/router-alert behavior and `ip6_mr_output()` for local multicast routing. Raw ICMPv6 sockets operate as multicast routing daemons through `MRT6_*` sockopts. PIM register devices (`pim6reg*`) integrate with PIM-SM user space. Fib notifiers, rtnetlink groups, and procfs expose route and VIF changes to observers.

## Risks
The unresolved cache queue uses separate locking and timeouts; leaks or missed timer deletion would strand packets or netlink requests. MFC/VIF updates mix RTNL, `mrt_lock`, `mfc_unres_lock`, RCU, and rhashtable operations, so ordering is critical. Forwarding decisions must avoid forwarding back to the incoming VIF except for defined wildcard behavior. PIM register paths duplicate whole packets to user space and must validate checksums and inner IPv6 lengths. Compat ioctls and sockopts require careful structure sizing and user-copy checks.

## Test/build signals
Build with IPv6 multicast routing, procfs, multiple multicast tables, PIM-SM v2, compat, and netfilter variations. Runtime tests should cover `MRT6_INIT/DONE`, VIF add/delete, MFC add/delete/proxy/wildcard entries, unresolved queue reports and expiry, PIM register receive/transmit, wrong-interface assert messages, route dumps/getroute, proc output, netdevice unregister cleanup, namespace teardown, and multicast forwarding counters.
