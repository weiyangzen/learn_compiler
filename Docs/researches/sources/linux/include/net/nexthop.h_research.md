# Research: sources/linux/include/net/nexthop.h

## Purpose
Defines the kernel's generic nexthop object model used by IPv4 FIB, IPv6 FIB, FDB nexthops, multipath groups, resilient groups, and nexthop hardware offload notifications.

## Important APIs/Data Structures
`struct nexthop`, `struct nh_info`, `struct nh_group`, `struct nh_res_table`, `struct nh_grp_entry`, `struct nh_config`, notifier payloads, and helpers such as `nexthop_get`, `nexthop_put`, `nexthop_select_path`, `nexthop_fib_nhc`, `nexthop_path_fib_result`, and `nexthop_path_fib6_result`.

Source inventory: 31 structs, 3 enums, 0 callback typedefs, 1 macros, and 35 function declarations or inline helpers. Representative structs: `nexthop`, `nh_config`, `net_device`, `in6_addr`, `nlattr`, `nl_info`, `nh_info`, `hlist_node`, plus 23 more. Representative enums: `nexthop_event_type`, `nh_notifier_info_type`. Representative macros: `NEXTHOP_VALID_USER_FLAGS`. Representative functions/helpers: `register_nexthop_notifier`, `unregister_nexthop_notifier`, `nexthop_set_hw_flags`, `nexthop_bucket_set_hw_flags`, `nexthop_res_grp_activity_update`, `nh_grp_hw_stats_report_delta`, `nexthop_find_by_id`, `nexthop_free_rcu`, `nexthop_get`, `refcount_inc_not_zero`, plus 25 more.

## Control Flow
Control flow is split between configuration-time lookups/notifiers and hot-path lookup helpers. Callers hold RTNL or RCU, select single or grouped nexthops, dereference `nh_info` or `nh_grp`, and then project the common `fib_nh_common` or `fib6_nh` into route results.

## Dependencies
The header includes `<linux/netdevice.h>`, `<linux/notifier.h>`, `<linux/route.h>`, `<linux/types.h>`, `<net/ip_fib.h>`, `<net/ip6_fib.h>`, `<net/netlink.h>`. Its include guard is `__LINUX_NEXTHOP_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Integrated with netlink route configuration, FIB route result construction, IPv6 fib6_info users, switchdev/offload notifiers, resilient group upkeep work, and FDB nexthop paths.

## Risks
RCU lifetime, refcount release through `call_rcu_hurry`, group member indexing, resilient bucket replacement, and blackhole/reject handling are correctness-sensitive. Translators must preserve the union layout assumption checked by `BUILD_BUG_ON` for `fib_nh_common` at offset zero.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/nexthop.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
