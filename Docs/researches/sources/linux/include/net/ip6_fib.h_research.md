# Research: sources/linux/include/net/ip6_fib.h

## Purpose
This header defines the IPv6 forwarding information base core types and entry points. It models IPv6 route configuration, trie nodes, route entries, nexthops, exception caches, route-table state, GC walkers, notifier payloads, and helper wrappers used by IPv6 route lookup and maintenance code.

## Important APIs and Data Structures
- `struct fib6_config` carries netlink/ioctl route-add/delete parameters including table, metric, prefix lengths, ifindex, flags, protocol, type, nexthop id, destination/source/prefsrc/gateway, metrics, multipath data, encapsulation, and FDB marker.
- `struct fib6_node`, `struct fib6_table`, and `struct fib6_walker` describe the IPv6 route trie, table lock, peer base, GC list, sequence counters, and traversal state.
- `struct fib6_info`, `struct fib6_nh`, `struct rt6_info`, and `struct fib6_result` represent route entries, per-nexthop data, destination cache objects, and lookup results.
- Inline helpers manage expiry (`fib6_set_expires`, `fib6_clean_expires`, `fib6_check_expired`), references (`fib6_info_hold`, `fib6_info_release`), cookies (`fib6_get_cookie_safe`, `rt6_get_cookie`), preferred source extraction, and route release (`ip6_rt_put`).
- Exported APIs include `fib6_lookup`, `fib6_table_lookup`, `fib6_select_path`, `fib6_add`, `fib6_del`, `fib6_clean_all`, `fib6_new_table`, `fib6_get_table`, `fib6_run_gc`, notifier calls, rules helpers, and metrics/hardware-flag updates.

## Control Flow
Route users build a `fib6_config`, allocate/init a `fib6_info` and nexthop, then insert it with `fib6_add` or `ip6_ins_rt` from related route code. Lookup enters `fib6_rule_lookup`, `fib6_lookup`, or `fib6_table_lookup`, fills `fib6_result`, and then path selection chooses a nexthop. Expiring routes and exceptions are added to table GC lists, aged through `fib6_age_exceptions` and `fib6_run_gc`, and finally released with RCU after refcounts reach zero.

## Dependencies
The file depends on IPv6 route UAPI constants, rtnetlink, spinlocks, notifier chains, dst entries, flow keys, IPv4 shared FIB nexthop structures, netlink metadata, inet peers, FIB notifier infrastructure, indirect calls, and optional BPF iterator declarations. Compile-time branches alter behavior for IPv6 subtrees, multiple tables, BPF, and disabled IPv6 support.

## Integration Points
It is the shared contract between IPv6 route lookup, route management, neighbor discovery default-router handling, route dumping, fib rules, BPF route iterators, and FIB event notifiers. `struct fib_nh_common` from IPv4 FIB is embedded through `struct fib6_nh`, tying IPv6 nexthop handling to common nexthop and lwtunnel infrastructure.

## Risks
Many helpers assume RCU read-side protection or table lock ownership, especially around `fib6_node`, GC list membership, and nexthop data. Incorrect refcount handling can leak or prematurely destroy routes. Expiry and sernum cookie helpers use memory-ordering assumptions. Subtree and multiple-table build options change route-source and rule behavior, so tests must cover relevant Kconfig variants.

## Test and Build Signals
Build coverage should include `CONFIG_IPV6`, `CONFIG_IPV6_SUBTREES`, `CONFIG_IPV6_MULTIPLE_TABLES`, and BPF syscall variants. Runtime signals include IPv6 route add/delete, multipath lookup, source-specific route behavior, PMTU exception aging, route dump/notifier events, and GC list cleanup.
