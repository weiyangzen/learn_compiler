# Research: sources/linux/net/ipv6/route.c

## Purpose

`route.c` is the central IPv6 routing implementation for this kernel subset. It connects the IPv6 FIB (`fib6_info`, `fib6_node`, `fib6_table`, `fib6_nh`) to destination cache objects (`rt6_info` / `dst_entry`), route lookup, route installation and deletion, PMTU and redirect exception routes, multipath selection, device and namespace lifecycle, rtnetlink route APIs, ioctl route APIs, proc/sysctl reporting, and optional BPF route iteration.

The file is not just a lookup engine. It also owns the IPv6 `dst_ops` implementation (`ip6_dst_ops_template`), special reject/prohibit/blackhole entries, per-CPU uncached route tracking, exception buckets attached to nexthops, netdevice event synchronization, and module-wide initialization/cleanup via `ip6_route_init()` and `ip6_route_cleanup()`.

## Important APIs and Data Structures

- `struct rt6_info` is the IPv6 destination object used at packet-routing time. This file allocates it with `ip6_dst_alloc()`, initializes it from a `fib6_result`, validates it in `ip6_dst_check()`, and releases references in `ip6_dst_destroy()` / `ip6_dst_ifdown()`.
- `struct fib6_info`, `struct fib6_node`, `struct fib6_table`, and `struct fib6_result` are the FIB-side route objects. `fib6_table_lookup()`, `ip6_pol_route_lookup()`, `ip6_pol_route()`, `ip6_route_input_lookup()`, and `ip6_route_output_flags()` bridge FIB results into `rt6_info` destinations.
- `struct fib6_nh` and `struct nexthop` carry next-hop state, devices, gateways, weights, lwtunnel state, per-CPU route pointers, and exception buckets. `fib6_nh_init()`, `fib6_nh_release()`, and `fib6_nh_release_dsts()` manage their lifetime.
- `struct rt6_exception_bucket` and `struct rt6_exception` implement per-nexthop cached exception routes for PMTU and redirects. They are protected by `rt6_exception_lock` and read under RCU.
- `struct uncached_list` is a per-CPU list for dsts not owned by normal FIB caches, used so device teardown can redirect references away from disappearing devices.
- `struct fib6_config` is the internal representation of route requests parsed from ioctl or rtnetlink. `rtm_to_fib6_config()` and `rtmsg_to_fib6_config()` populate it.
- `ip6_dst_ops_template` defines the IPv6 `dst_ops`: route validation, MTU, PMTU update, redirect handling, neighbor lookup, negative advice, GC, and link failure callbacks.
- `rtm_ipv6_policy` defines accepted rtnetlink attributes for route add/delete/get operations.
- `ipv6_route_table_template` defines sysctl knobs such as route cache GC thresholds, PMTU expiry, minimum advertised MSS, and device-down notification behavior.

Important exported or externally visible APIs include `ip6_dst_alloc()`, `ip6_route_lookup()`, `rt6_lookup()`, `ip6_pol_route()`, `ip6_route_input_lookup()`, `ip6_route_input()`, `ip6_route_output_flags()`, `ip6_blackhole_route()`, `ip6_update_pmtu()`, `ip6_sk_update_pmtu()`, `ip6_redirect()`, `ip6_sk_redirect()`, `icmp6_dst_alloc()`, `fib6_nh_init()`, `ip6_route_add()`, `ip6_del_rt()`, `ipv6_route_ioctl()`, `addrconf_f6i_alloc()`, `rt6_sync_up()`, `rt6_disable_ip()`, `rt6_mtu_change()`, `inet6_rt_notify()`, and `fib6_info_hw_flags_set()`.

## Control Flow

Lookup begins with input or output flow construction. `ip6_route_input()` builds a `flowi6` from the skb IPv6 header, optionally dissects flow keys for multipath hashing, and installs a no-reference dst from `ip6_route_input_lookup()`. Output lookup flows through `ip6_route_output_flags()` and `ip6_route_output_flags_noref()`, which choose strict interface flags for link-local, multicast, bound-device, or source-constrained cases.

Both input and output converge on policy rule lookup through `fib6_rule_lookup()`, using callbacks such as `ip6_pol_route_input()`, `ip6_pol_route_output()`, and `ip6_pol_route_lookup()`. These callbacks traverse the FIB tree via `fib6_node_lookup()`, select a route with `rt6_select()` and `fib6_select_path()`, apply device/source constraints with `rt6_device_match()`, and backtrack with `fib6_backtrack()` when a node does not yield a usable route.

After a `fib6_result` is selected, the file first searches nexthop exception buckets with `rt6_find_cached_rt()`. If no exception route exists, normal traffic uses per-CPU route copies via `rt6_get_pcpu_route()` / `rt6_make_pcpu_route()`, while some gateway or known-nexthop cases allocate uncached cache routes with `ip6_rt_cache_alloc()`. `ip6_create_rt_rcu()` is the fallback allocator for direct FIB results and reject routes.

Route addition from rtnetlink starts in `inet6_rtm_newroute()`, parses into `fib6_config`, defaults the metric, and calls either `ip6_route_add()` or `ip6_route_multipath_add()`. `ip6_route_add()` validates user-facing flags, creates a `fib6_info`, initializes nexthop/device/lwtunnel state, validates preferred source, and inserts into the FIB with `fib6_add()`. Deletion starts in `inet6_rtm_delroute()` and uses `ip6_route_del()`, which can delete normal FIB entries or cached exception routes when `RTM_F_CLONED` maps to `RTF_CACHE`.

PMTU updates enter through dst ops (`ip6_rt_update_pmtu()`), ICMP helpers (`ip6_update_pmtu()`), or socket helpers (`ip6_sk_update_pmtu()`). The core `__ip6_rt_update_pmtu()` either updates an existing route metric or allocates a new `RTF_CACHE` exception route with a lower MTU and inserts it with `rt6_insert_exception()`. Device MTU changes use `rt6_mtu_change()` to walk FIB entries and update route metrics plus exception metrics.

Redirect handling is split between `ip6_redirect()` / `ip6_sk_redirect()` and `rt6_do_redirect()`. The file validates redirect source, target, neighbor discovery options, local forwarding/accept settings, and current nexthop matching. Accepted redirects create a gateway exception route and notify `NETEVENT_REDIRECT`.

Multipath handling includes hash calculation (`rt6_multipath_hash()` with policies for L3, L4, inner, and custom fields), weighted upper-bound maintenance (`rt6_multipath_rebalance()`), sibling notifications, add/delete batching, and route selection with `fib6_select_path()`.

Initialization creates the `ip6_dst_cache` kmem cache, initializes blackhole dst entries, registers per-net operations, initializes FIB6, XFRM, fib rules, rtnetlink handlers, netdevice notifiers, optional BPF iterators, and per-CPU uncached lists. Cleanup unwinds those registrations in reverse order.

## Dependencies

The file depends heavily on IPv6 core headers and subsystems: `net/ipv6.h`, `net/ip6_fib.h`, `net/ip6_route.h`, neighbor discovery (`net/ndisc.h`), address configuration (`net/addrconf.h`), XFRM, lwtunnel, rtnetlink, nexthop, l3mdev, flow dissector, SNMP stats, and sysctl/proc infrastructure. It uses RCU, spin locks, per-CPU storage, refcounted netdevices and inet6 devices, siphash and random values for exception hashing/depth randomization, and optional build-time features such as `CONFIG_IPV6_MULTIPLE_TABLES`, `CONFIG_IPV6_SUBTREES`, `CONFIG_IPV6_ROUTE_INFO`, `CONFIG_PROC_FS`, `CONFIG_SYSCTL`, `CONFIG_BPF_SYSCALL`, and `CONFIG_IPV6_ROUTER_PREF`.

It integrates with route rules through `fib6_rule_lookup()`, FIB mutation through `fib6_add()` / `fib6_del()`, nexthop objects through `nexthop_for_each_fib6_nh()`, lwtunnel state through `fib_nh_common_init()` and `lwtunnel_fill_encap()`, and packet delivery through `ip6_input`, `ip6_forward`, `ip6_output`, multicast output, and discard/prohibit handlers.

## Integration Points

- Packet input path: `ip6_route_input()` assigns skb dsts for IPv6 receive/forwarding paths.
- Packet output path: `ip6_route_output_flags()` and wrappers used by sockets, tunnel modules, PMTU/redirect handling, and ICMP.
- Neighbor discovery: `ip6_neigh_lookup()`, `ip6_confirm_neigh()`, redirect validation, router reachability probing, and `neigh_ifdown()`.
- Address configuration: default router and route-info management (`rt6_add_dflt_router()`, `rt6_route_rcv()`), local route allocation (`addrconf_f6i_alloc()`), source address removal, and router-to-host cleanup.
- Rtnetlink/ioctl: RTM new/delete/get route handlers, `inet6_rt_notify()`, route dump formatting, and legacy `SIOCADDRT` / `SIOCDELRT`.
- Device lifecycle: `rt6_sync_up()`, `rt6_sync_down_dev()`, `rt6_disable_ip()`, loopback special entry notifier, and uncached dst flushing.
- Lightweight tunnel users: route nexthops can carry `fib_nh_lws`; this file accounts for lwtunnel headroom, redirects dst output/input to tunnel ops, parses encap attributes, and dumps encap info.
- Observability: `/proc/net/ipv6_route`, `/proc/net/rt6_stats`, sysctls, tracepoint `fib6_table_lookup`, route notifications, hardware offload flags, and optional BPF iterator registration.

## Risks

- Concurrency is intricate. Many paths combine RCU, per-CPU route pointers, spin locks, bottom-half disabling, dst refcounts, and netdevice/inet6 device references. Small refcount or lock ordering changes can cause use-after-free, leaks, or route-cache corruption.
- Exception buckets deliberately encode a flushed bit in the low pointer bit and are shared by PMTU and redirect routes. Changes must preserve pointer masking, flush semantics, and lock coverage.
- Lookup can return no-reference dsts under `RT6_LOOKUP_F_DST_NOREF`; callers must either stay under RCU or safely acquire a reference. Misusing `ip6_route_output_flags_noref()` or `ip6_pol_route()` flags is dangerous.
- Multipath route add/delete uses sibling lists, partial rollback, user notifications, and kernel notifier events. Inconsistent rollback or notification ordering can expose transient route states to userspace or offload consumers.
- Gateway validation has IPv6-specific rules with exceptions for mapped addresses, onlink routes, tunnel-like devices, tentative local addresses, and link-local gateways. Relaxing checks can create routing loops or invalid redirects.
- PMTU logic intentionally ignores a locked MTU for IPv6 discovery updates in some paths. Treating IPv6 MTU lock like IPv4 would break RFC-required PMTU behavior.
- Device teardown must handle normal FIB entries, per-CPU cached dsts, uncached lists, special entries, and neighbor tables. Missing one path can leave dsts pointing at freed devices.
- Build-time feature combinations change structure fields and control paths. `CONFIG_IPV6_SUBTREES`, `CONFIG_IPV6_MULTIPLE_TABLES`, `CONFIG_PROC_FS`, and BPF support all alter expected behavior.

## Test/Build Signals

- Compile coverage should include IPv6 with route rules, multiple tables, subtrees, proc/sysctl, BPF iterator, router preference, and lwtunnel options where possible.
- Route API tests should cover RTM new/delete/get, strict getroute validation, `RTA_NH_ID`, multipath add/replace/append/delete, route dump filters, ioctl add/delete, reject/prohibit/blackhole routes, and lwtunnel encap dump/compare behavior.
- Packet-path tests should exercise input and output lookups, link-local and multicast strict interface lookups, ICMPv6 error multipath hashing, source-specific route lookup, no-route/prohibit drops, blackhole dst creation, and XFRM lookup for ICMP dst allocation.
- PMTU and redirect tests should verify exception insertion, duplicate replacement, expiry/GC, lower and higher MTU updates, socket dst refresh, redirect source validation, on-link redirects, and neighbor update notifications.
- Device lifecycle tests should cover NETDEV_DOWN, NETDEV_CHANGE, NETDEV_UNREGISTER, loopback registration, carrier changes, multipath rebalance after nexthop death/revival, and uncached route flushing.
- Runtime observability checks include `/proc/net/ipv6_route`, `/proc/net/rt6_stats`, route netlink notifications, sysctl route cache flush, and tracepoint emission from FIB lookups.
