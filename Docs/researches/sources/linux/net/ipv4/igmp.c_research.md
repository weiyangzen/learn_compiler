# Research: sources/linux/net/ipv4/igmp.c

## Purpose
`igmp.c` implements IPv4 multicast group membership management and the Internet Group Management Protocol. It handles IGMPv1/v2/v3 report/query packet processing, source-specific multicast filters, per-device multicast membership state, socket multicast join/leave APIs, netlink multicast-address notifications, procfs inspection, and netdevice/per-netns integration.

## Important APIs and Data Structures
- Device membership is represented by `struct ip_mc_list` objects on `in_device->mc_list`, optionally accelerated by `in_device->mc_hash`.
- Source filters use `struct ip_sf_list` at the device level and `struct ip_sf_socklist` at the socket level.
- Socket memberships are stored in `inet_sock->mc_list` as `struct ip_mc_socklist`.
- Exported/group APIs include `__ip_mc_inc_group()`, `ip_mc_inc_group()`, `__ip_mc_dec_group()`, `ip_mc_join_group()`, `ip_mc_leave_group()`, `ip_mc_check_igmp()`, `ip_mc_source()`, `ip_mc_msfilter()`, `ip_mc_msfget()`, `ip_mc_gsfget()`, `ip_mc_sf_allow()`, `ip_mc_drop_socket()`, and `ip_check_mc_rcu()`.
- IGMP packet handlers include `igmp_rcv()`, `igmp_heard_query()`, `igmp_heard_report()`, `igmp_send_report()`, `igmpv3_send_report()`, and `igmpv3_send_cr()`.
- Timers include per-membership report timers plus per-interface general-query and interface-change timers.

## Control Flow
On device initialization, `ip_mc_init_dev()` initializes multicast timers and tomb-list locking. `ip_mc_up()` resets IGMP parameters, joins the all-hosts group, restores delete records, and starts membership reporting. `ip_mc_down()` drops memberships, cancels timers, and leaves all-hosts. `ip_mc_destroy_dev()` fully clears timers, delete records, memberships, and source lists.

Socket joins call `ip_mc_join_group()` or `ip_mc_join_group_ssm()`, which resolve the target `in_device`, validate duplicate and membership limits, allocate a socket membership, and call `____ip_mc_inc_group()`. That device-level helper finds or creates `struct ip_mc_list`, increments users, initializes source mode/counts, updates hardware multicast filters, restores pending IGMPv3 delete records, sends join reports/change records, emits rtnetlink notifications, and signals multicast route changes. Leaves reverse the process through `ip_mc_leave_group()`, `ip_mc_leave_src()`, `__ip_mc_dec_group()`, and `__igmp_group_dropped()`.

Incoming IGMP packets enter `igmp_rcv()` with RCU held. The function resolves L3 master devices, validates `in_device`, checksum, and type, then dispatches membership queries to `igmp_heard_query()` and reports to `igmp_heard_report()`. Queries update v1/v2/v3 querier state, timer intervals, QRV/QQIC parameters, source marks, and report timers. Reports from other hosts stop local timers to suppress duplicate reports.

Report construction differs by protocol generation. IGMPv1/v2 use `igmp_send_report()` to build a small IP packet with router-alert option and IGMP header. IGMPv3 uses `igmpv3_newpack()`, `add_grec()`, and `igmpv3_sendpack()` to build one or more reports with group records and source lists, respecting MTU, local multicast report sysctl, INCLUDE/EXCLUDE modes, change-record counts, and tomb lists.

Source filter APIs modify socket-level lists and then reconcile device-level source counts. `ip_mc_add_src()` and `ip_mc_del_src()` track include/exclude counts, detect filter mode changes, update old/new source state, and trigger IGMPv3 interface-change reports when the effective membership changes.

Procfs initialization creates `/proc/net/igmp` and `/proc/net/mcfilter` iterators, and per-netns init also creates the multicast autojoin control socket. A netdevice notifier handles `NETDEV_RESEND_IGMP` by immediately re-sending join reports.

## Dependencies
- Core IPv4 device state from `struct in_device` and IPv4 devconf/sysctl fields.
- IP routing/output helpers for sending IGMP packets and selecting devices.
- ARP multicast mapping and `dev_mc_add()` / `dev_mc_del()` for link-layer multicast filters.
- RCU, RTNL, spinlocks, timers, and reference counting for concurrent packet, socket, and device lifetimes.
- Rtnetlink notification helpers for multicast address add/delete events.
- Optional `CONFIG_IP_MULTICAST`, `CONFIG_IP_MROUTE`, `CONFIG_IP_PIMSM_V1`, and `CONFIG_PROC_FS` blocks.

## Integration Points
- Socket option code calls the join/leave/source-filter functions to implement IPv4 multicast socket options.
- IPv4 receive paths can call `ip_mc_check_igmp()` to validate IGMP packets and `ip_check_mc_rcu()` to decide multicast delivery.
- Multicast routing is notified through `ip_rt_multicast_event()` when memberships or source filters change.
- Netdevice lifecycle hooks call `ip_mc_init_dev()`, `ip_mc_up()`, `ip_mc_down()`, `ip_mc_destroy_dev()`, `ip_mc_unmap()`, and `ip_mc_remap()`.
- Rtnetlink listeners receive membership notifications built by `inet_fill_ifmcaddr()`.
- Procfs readers consume the seq iterators for membership and source-filter state.

## Risks
- The file mixes RTNL-protected list manipulation, RCU packet-side reads, spinlocked per-group source state, and timer-held references. Lifetime and locking changes are high risk.
- IGMPv3 source-filter state transitions are subtle. Incorrect INCLUDE/EXCLUDE counts or tomb-list handling can produce wrong multicast delivery or incorrect change reports.
- Packet construction must fit MTU and maintain router-alert IP options, checksums, TTL 1, and correct source selection; regressions can make routers ignore reports.
- Query handling compatibility with v1/v2 queriers affects whether hosts send v3 source-specific reports or older reports.
- Procfs iterators lock source-filter lists while walking across devices; iterator changes must preserve unlock paths in `stop()`.
- Memory accounting for socket filter lists uses `sk_omem_alloc`; failure to subtract before RCU free can trigger leak warnings.

## Test and Build Signals
- Build should cover `CONFIG_IP_MULTICAST` enabled and disabled, procfs enabled and disabled, and optional PIM/mroute paths.
- Protocol tests should cover IGMPv1/v2/v3 general queries, group-specific queries, group-and-source-specific queries, report suppression, leave messages, local multicast report suppression, and querier version fallback.
- Socket API tests should cover ASM joins/leaves, SSM joins, source add/drop, full-state `IP_MSFILTER`, `MCAST_INCLUDE` empty leave behavior, duplicate joins, membership limits, and max source-filter limits.
- Device lifecycle tests should cover up/down, destroy, unmap/remap, and `NETDEV_RESEND_IGMP`.
- Procfs and rtnetlink tests should verify `/proc/net/igmp`, `/proc/net/mcfilter`, and multicast address notifications.
