# Research: sources/linux/include/net/ip_fib.h

## Purpose
This header defines IPv4 FIB configuration, nexthop, route table, lookup result, notifier, multipath hash, and lifecycle interfaces. It also provides common nexthop fields reused by IPv6 routing.

## Important APIs and Data Structures
- `struct fib_config` is the route configuration payload with destination length, DSCP, protocol, scope, type, gateway family, table, destination, gateway, output interface, flags, priority, preferred source, metrics, multipath data, and encapsulation.
- `struct fib_nh_common`, `struct fib_nh`, and `struct fib_info` represent shared nexthop state, IPv4 nexthops, and route information with metrics, reference counts, nexthop arrays, and optional nexthop objects.
- `struct fib_table`, `struct fib_result`, `struct fib_dump_filter`, `struct fib_rt_info`, and notifier structs define lookup/dump state and event payloads.
- APIs cover table lookup/insert/delete/dump/flush, rule-aware lookup, nexthop validation/init/release, notifier registration, route sync on device changes, multipath hash/selection, proc setup, and netlink dump validation.
- Inline helpers manage table lookup variants for multiple-table and single-table builds, reference counting, DSCP matching, classid tags, l3mdev matching, and multipath hash key construction.

## Control Flow
Route add/delete passes a `fib_config` to table mutation functions. Lookup calls `fib_lookup`, which either uses custom rules via `__fib_lookup` or directly searches main/default tables with `fib_table_lookup`; `-EAGAIN` is normalized to `-ENETUNREACH`. Successful results are passed to path selection and route construction. Device and MTU changes trigger sync functions that update or invalidate affected nexthops.

## Dependencies
The header depends on flow structures, seq files, RCU, FIB notifiers/rules, DSCP helpers, inet peers, per-CPU data, notifiers, refcounts, IPv4 UAPI route headers, lwtunnel state, l3mdev helpers, and flow dissector/hash helpers.

## Integration Points
It integrates IPv4 forwarding with netlink route management, FIB rules, VRF/l3mdev, lwtunnel encapsulation, nexthop objects, route dumps, procfs, hardware offload notifications, source validation, and common multipath hashing used by IPv4 and IPv6.

## Risks
The single-table and multiple-table inline paths differ significantly, so assumptions about custom rules or table presence can break under different Kconfig. Refcounting of `fib_info` and nexthop lifetime is central. Multipath hash field constants are user API and must only grow compatibly. RCU protection is required around table and nexthop access.

## Test and Build Signals
Build variants should include `CONFIG_IP_MULTIPLE_TABLES`, `CONFIG_IP_ROUTE_MULTIPATH`, `CONFIG_IP_ROUTE_CLASSID`, and procfs. Runtime signals include route add/delete/dump, source validation, VRF route lookup, nexthop device down/up, MTU sync, multipath hashing, and notifier delivery.
