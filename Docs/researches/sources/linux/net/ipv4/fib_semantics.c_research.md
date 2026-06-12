# Research: sources/linux/net/ipv4/fib_semantics.c

## Purpose

`fib_semantics.c` owns the semantic layer of IPv4 routes: shared `struct fib_info` allocation and de-duplication, nexthop initialization and validation, route metrics, preferred source selection, multipath weighting and selection, route dump formatting, nexthop/device synchronization on address or link events, PMTU exception updates, and route notification message construction.

## Important APIs/Data Structures

- `fib_props` maps route types to their default error behavior and maximum/minimum scope constraints.
- `fib_nh_common_release()`, `fib_nh_release()`, `free_fib_info()`, and `fib_release_info()` implement nexthop and route-info lifetime management with RCU, refcounts, per-cpu cached routes, exception hashes, lwtunnel state, and netdevice references.
- The per-net `fib_info_hash` is split into route-info hash buckets and preferred-source hash buckets. `fib_info_hash_grow()`, `fib_find_info()`, and `fib_find_info_nh()` de-duplicate equivalent route infos.
- `fib_create_info()` is the central constructor for `struct fib_info` from `struct fib_config`.
- `fib_nh_init()`, `fib_nh_common_init()`, `fib_check_nh()`, `fib_check_nh_v4_gw()`, `fib_check_nh_v6_gw()`, and `fib_check_nh_nongw()` initialize and validate nexthop devices, gateways, flags, lwtunnel state, and scope.
- `fib_nh_match()` and `fib_metrics_match()` compare route configs against existing route infos for delete/replace semantics.
- `fib_nlmsg_size()`, `rtmsg_fib()`, `fib_nexthop_info()`, `fib_add_nexthop()`, and `fib_dump_info()` format routes and nexthops for rtnetlink notifications and dumps.
- `fib_sync_down_addr()`, `fib_sync_down_dev()`, `fib_sync_up()`, and `fib_sync_mtu()` update route/nexthop state after address, device, carrier, unregister, or MTU changes.
- `fib_select_path()`, `fib_select_default()`, and `fib_select_multipath()` choose the final nexthop and source address for a lookup result.

## Control Flow

Route insertion reaches `fib_create_info()` from table code after frontend parsing. The constructor validates route type, scope, disallowed flags, nexthop-id existence, multipath count, metrics, and preferred source. It initializes either a nexthop object reference or embedded `fib_nh` array, validates nexthop reachability/scope against IPv4 or IPv6 gateway rules, computes source addresses, rebalances multipath weights, and then de-duplicates against the route-info hash. New route infos are inserted into the main hash, optional preferred-source hash, nexthop object list, and per-device nexthop hash.

Route deletion or replacement eventually calls `fib_release_info()`, which removes the route info from hashes/lists, marks it dead with `WRITE_ONCE()`, drops the client reference, and frees after an RCU grace period. Device/address events flow through sync helpers: address removal marks route infos using the removed preferred source as dead; device down/change/unregister marks affected nexthops `LINKDOWN` and/or `DEAD`, emits nexthop notifiers, updates route flags, and rebalances multipath; device up clears flags where possible and emits add notifiers. MTU changes walk nexthop exceptions and update cached PMTU values.

Lookup result post-processing calls `fib_select_path()`. If multipath is available, a hash chooses a usable nexthop, optionally preferring one with a matching source address and valid neighbor. If the result is one of multiple default routes, `fib_select_default()` considers neighbor liveness and route ordering. Finally, missing source addresses are filled from the route preferred source, cached nexthop source, or l3mdev-aware interface selection.

## Dependencies

The file depends on IPv4 FIB table data structures from `fib_lookup.h`, generic nexthop objects, netdevice references and per-device nexthop hashes, ARP and optional IPv6 neighbor/gateway validation, lwtunnel encapsulation, rtnetlink metrics, TCP congestion-control metric lookup, route cache/exception structures, FIB notifier APIs, address selection from `devinet.c`, and optional multipath/classid/IPv6 support.

## Integration Points

`fib_frontend.c` uses this file for route-info creation, route dump formatting, source address selection, device/address synchronization, and path selection. `fib_lookup.h` declares many of this file's exported helpers and the `fib_props` table. `fib_notifier.c` is reached through `call_fib4_notifiers()` when nexthop state changes. Nexthop object code integrates through `nexthop_find_by_id()`, `nexthop_get()`, `nexthop_cmp()`, `fib_check_nexthop()`, and route dump compatibility. Netdevice and address events from `devinet.c` and `fib_frontend.c` drive sync helpers.

## Risks

The largest risks are reference/lifetime errors around RCU-protected `fib_info`, netdevice holds, lwtunnel state, per-cpu cached routes, and exception hashes. Nexthop validation has historically complex semantics: gateway addresses may be local, on-link, resolved by recursive lookup, forced by `RTNH_F_ONLINK`, or IPv6 gateways for IPv4 routes. Multipath weight rebalance must exclude dead or ignored-linkdown nexthops and keep upper bounds consistent with selection. Preferred-source validation and caching must follow address-generation changes or stale source addresses can leak into route results. Route dump compatibility with nexthop objects depends on `sysctl_nexthop_compat_mode`.

## Test/Build Signals

Build signals include IPv4 FIB with multipath, nexthop objects, IPv6 gateway support, classid, lwtunnel encapsulation, and notifier support. Runtime signals include route add/delete/replace for unicast/local/broadcast/unreachable/prohibit/blackhole routes, invalid scope/gateway/prefsrc rejection, nexthop-id routes, multipath routes with weights and encapsulation, route dumps and notifications, device carrier up/down and unregister, MTU changes updating PMTU exceptions, address deletion invalidating preferred-source routes, multipath selection under neighbor/linkdown settings, and net namespace FIB semantics initialization/exit.
