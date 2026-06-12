# Research: sources/linux/net/ipv4/route.c

## Purpose

`route.c` is the IPv4 route resolution and route-destination implementation for the networking stack. It binds FIB lookup results to `struct rtable`/`struct dst_entry` objects, validates inbound sources and destinations, handles multicast/broadcast/local/forwarding cases, maintains nexthop exception state for redirects and PMTU, exposes route diagnostics through procfs and rtnetlink, and initializes IPv4 route-wide per-network-namespace state.

The file is not the FIB table implementation itself; it consumes FIB results from `fib_lookup()`, `fib_select_path()`, and related helpers. Its main job is turning a flow, skb, socket, or netlink route-get request into an actionable `dst` with input/output callbacks, metrics, gateway state, and cache lifetime.

## Important APIs and Data Structures

- `struct dst_ops ipv4_dst_ops`: destination operation table for normal IPv4 routes. It supplies validation (`ipv4_dst_check()`), MTU/advmss queries, PMTU update, redirect handling, neighbour lookup/confirmation, destruction, and local output.
- `struct dst_ops ipv4_dst_blackhole_ops`: destination operations for blackhole routes created by `ipv4_blackhole_route()`.
- `struct rtable`: IPv4 route object allocated through `rt_dst_alloc()` or cloned through `rt_dst_clone()`. Important fields set here include `rt_genid`, `rt_flags`, `rt_type`, `rt_is_input`, `rt_iif`, `rt_pmtu`, `rt_mtu_locked`, `rt_uses_gateway`, `rt_gw_family`, and gateway address fields.
- `struct flowi4`: flow key built from sockets, skb headers, or netlink input by `__build_flow_key()`, `build_skb_flow_key()`, `build_sk_flow_key()`, and `ip_rt_build_flow_key()`.
- `struct fib_result`, `struct fib_info`, and `struct fib_nh_common`: FIB lookup outputs consumed by `__mkroute_input()`, `__mkroute_output()`, `rt_set_nexthop()`, PMTU updates, redirect updates, and multipath selection.
- `struct fib_nh_exception`: nexthop exception state used for PMTU and ICMP redirect data. Exceptions are hashed per nexthop, protected by `fnhe_lock`, accessed under RCU, and can cache input/output `rtable` pointers.
- Per-CPU route cache/stat state: `rt_cache_stat`, `rt_uncached_list`, optional `ip_rt_acct`, and per-nexthop output route pointers.
- Exported route APIs include `rt_cache_flush()`, `__ip_select_ident()`, `ipv4_update_pmtu()`, `ipv4_sk_update_pmtu()`, `ipv4_redirect()`, `ipv4_sk_redirect()`, `ip_route_input_noref()`, `rt_dst_alloc()`, `rt_dst_clone()`, and `ip_route_output_flow()`.

## Control Flow

Ingress routing enters through `ip_route_input_noref()`. It wraps `ip_route_input_rcu()` in an RCU read-side section. Multicast destinations are handled first by `ip_route_input_mc()` after source validation in `ip_mc_validate_source()`. Non-multicast traffic goes to `ip_route_input_slow()`, which rejects martian sources/destinations, builds a `flowi4`, performs `fib_lookup()`, handles broadcast/local/unreachable results, and builds either a local route or a forwarding route. Forwarding routes pass through `ip_mkroute_input()` and `__mkroute_input()`, where source validation, redirect eligibility, nexthop exception lookup, route-cache reuse, `rtable` allocation, nexthop binding, lightweight tunnel redirects, and skb dst installation happen.

Egress routing is centered on `ip_route_output_key_hash()` and `ip_route_output_key_hash_rcu()`. The resolver normalizes source, destination, output-interface, multicast, broadcast, local, and loopback cases; calls `fib_lookup()` when needed; selects a path; then delegates construction to `__mkroute_output()`. `__mkroute_output()` validates the output device, adjusts route type/flags for broadcast/multicast/local cases, checks or fills exception/per-CPU nexthop caches, allocates an `rtable`, sets multicast routing callbacks if needed, and finalizes nexthop state through `rt_set_nexthop()`. `ip_route_output_flow()` wraps output route lookup with optional XFRM route lookup for protocol-bearing flows.

PMTU and redirect state flows through nexthop exceptions. `ip_rt_update_pmtu()`, `ipv4_update_pmtu()`, and `ipv4_sk_update_pmtu()` build or reuse a flow key, obtain a route if necessary, then call `__ip_rt_update_pmtu()`. That function bounds MTU by namespace policy, looks up the FIB result, handles multipath by updating all nexthops when configured, and calls `update_or_create_fnhe()`. Redirect handling starts at `ip_do_redirect()`, `ipv4_redirect()`, or `ipv4_sk_redirect()`, which call `__ip_do_redirect()` to validate ICMP redirect data, neighbour reachability, device policy, and FIB path before writing a redirect gateway exception.

Route validation and lifetime are handled by `ipv4_dst_check()`, which accepts only non-expired dsts still marked `DST_OBSOLETE_FORCE_CHK`. Exception expiry is checked in `find_exception()`. Cache insertion uses `rt_cache_route()` for per-nexthop route pointers and `rt_bind_exception()` for exception-local route pointers; failure to cache puts routes on the per-CPU uncached list.

Diagnostics and management include proc seq handlers for route cache/stat/accounting when procfs support is built, `inet_rtm_getroute()` for `RTM_GETROUTE`, `rt_fill_info()` for netlink route replies, `fib_dump_info_fnhe()` for dumping exception-backed cached routes, and sysctl tables for route cache/redirect/error/PMTU settings when `CONFIG_SYSCTL` is enabled.

Initialization is performed by `ip_rt_init()`: it allocates IP ID hash state, initializes uncached lists, optional classid accounting, route slab/dst counters, device and FIB subsystems, proc files, XFRM, RTNL handlers, route sysctls, namespace defaults, generation IDs, and inet peer state. `ip_static_sysctl_init()` registers early static route sysctls for the init namespace.

## Dependencies

This file depends on the core networking objects `sk_buff`, `sock`, `net_device`, `dst_entry`, route/FIB headers, neighbour/ARP state, inet device configuration, net namespaces, l3mdev, lightweight tunnels, XFRM, rtnetlink, procfs/sysctl, ICMP, multicast routing, and secure sequence/IP ID helpers. Compile-time feature gates include `CONFIG_SYSCTL`, `CONFIG_PROC_FS`, `CONFIG_IP_ROUTE_MULTIPATH`, `CONFIG_IP_ROUTE_CLASSID`, `CONFIG_IP_MROUTE`, `CONFIG_IP_ROUTE_VERBOSE`, and `CONFIG_XFRM`.

`route.c` reads many per-interface and per-namespace policy knobs, including forwarding, redirect, martian logging, route-localnet, no-policy, no-xfrm, PMTU use, PMTU minima, route MTU expiry, multipath hash policy/fields, and broadcast/multicast forwarding controls.

## Integration Points

- IP receive path installs an skb destination via `ip_route_input_noref()` and consumes the resulting `dst.input` callback (`ip_local_deliver`, `ip_forward`, `ip_error`, multicast routing, or tunnel input).
- IP transmit and socket paths call output lookup helpers such as `ip_route_output_key_hash()` and `ip_route_output_flow()` to obtain `dst.output` callbacks (`ip_output`, multicast output, discard for blackholes, or XFRM-wrapped paths).
- ICMP PMTU and redirect paths update route exception state through exported PMTU/redirect functions.
- FIB code supplies lookup results and receives route-cache/exception dump support through `fib_dump_info_fnhe()`.
- Neighbour state is used for redirect validation and dst neighbour lookups.
- Netlink integrates through an RTNL `RTM_GETROUTE` handler registered by `ip_rt_init()`.
- Sysctl integration exposes `net/ipv4/route` global and per-netns route controls.
- Procfs integration exposes route cache/stat/accounting views when enabled.

## Risks

- Route validity is split across dst obsolete values, route expiry, namespace generation IDs, exception generation IDs, device state, and RCU lifetime. Incorrect ordering can create stale dst reuse, use-after-free, or missed invalidation.
- Nexthop exception handling mutates cached routes in place and replaces RCU pointers under `fnhe_lock`; changes here are concurrency-sensitive.
- PMTU and redirect updates rely on reconstructing the same flow key used by the original traffic. Any mismatch in marks, oif, source-route options, bridge handling, or socket state can update the wrong exception or fail to update.
- Source validation and martian checks are security-sensitive because they enforce anti-spoofing, loopback isolation, broadcast behavior, and forwarding policy.
- Multipath hashing affects flow distribution and must preserve expected behavior across skb and flow-only lookups, including encapsulated traffic and ICMP errors.
- Sysctl/proc/netlink paths expose mutable state to userspace; table sizes, per-netns pointer rebasing, and attribute validation are common failure points.

## Test and Build Signals

- Build coverage should include configurations with and without `CONFIG_SYSCTL`, `CONFIG_PROC_FS`, `CONFIG_IP_ROUTE_MULTIPATH`, `CONFIG_IP_MROUTE`, `CONFIG_XFRM`, and `CONFIG_IP_ROUTE_CLASSID`, because large sections are conditional.
- Functional signals include successful IPv4 local delivery, forwarding, no-route errors, multicast/broadcast routing, `ip route get`, PMTU discovery, ICMP redirect handling, route cache flushing through `/proc/sys/net/ipv4/route/flush`, and namespace teardown/recreation.
- Regression tests should exercise martian filtering, route-localnet policy, source address selection, output-interface constrained routes, nexthop exception expiry, multipath hash policy changes, and netlink strict validation for `RTM_GETROUTE`.
- Runtime counters and observability include route proc entries, netlink route replies, `RT_CACHE_STAT_INC()` counters where exposed, ICMP errors/redirects, and per-route cacheinfo/metrics in rtnetlink output.
