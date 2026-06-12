# Research: sources/linux/net/ipv4/nexthop.c

## Purpose
This file implements generic nexthop objects for IPv4 and IPv6 routing. It manages single nexthops, multipath groups, resilient groups with bucket migration, rtnetlink create/delete/get/dump operations, notifier integration for hardware offload users, netdevice reactions, and per-network lifecycle.

## Important APIs and data structures
- `struct nexthop`, `struct nh_info`, `struct nh_group`, `struct nh_grp_entry`, `struct nh_res_table`, and `struct nh_res_bucket` are the core object model.
- `nexthop_find_by_id()`, `nexthop_select_path()`, `fib_check_nexthop()`, `fib6_check_nexthop()`, and `nexthop_for_each_fib6_nh()` are exported routing-facing APIs.
- `register_nexthop_notifier()`, `unregister_nexthop_notifier()`, `nexthop_set_hw_flags()`, `nexthop_bucket_set_hw_flags()`, and `nexthop_res_grp_activity_update()` are exported offload-facing APIs.
- Netlink handlers include `rtm_new_nexthop()`, `rtm_del_nexthop()`, `rtm_get_nexthop()`, `rtm_dump_nexthop()`, `rtm_get_nexthop_bucket()`, and `rtm_dump_nexthop_bucket()`.
- Per-net state stores an ID-indexed red-black tree, device hash table, sequence counter, last allocated ID, and blocking notifier chain.

## Control flow
Initialization registers per-net nexthop state, a netdevice notifier, and rtnetlink handlers. Creating a nexthop parses netlink attributes into `struct nh_config`, validates family/group constraints, resolves devices under RTNL, builds either a single IPv4/IPv6 nexthop or a group, and inserts it into the per-net red-black tree. Replacement validates all existing IPv4/IPv6 FIB users and group memberships before swapping single info or group arrays through RCU, emitting notifier and rtnetlink updates.

Single nexthops wrap `fib_nh` or `fib6_nh` and may be blackhole or FDB nexthops. Hash-threshold groups compute weighted upper bounds and select a path by hash while skipping invalid neighbors for route nexthops. Resilient groups allocate a bucket table, assign desired bucket counts by weight, migrate buckets toward underweight nexthops, and schedule delayed upkeep based on idle and unbalanced timers. Bucket changes can notify hardware listeners and optionally emit rtnetlink bucket notifications.

Deletion removes the object from the tree, emits delete notifications, detaches FIB users, removes group memberships, cancels resilient upkeep, updates route caches, and releases references after RCU grace periods. Netdevice down/unregister/change events remove nexthops tied to failing devices; MTU changes update cached nexthop MTU data and flush routes.

## Dependencies
The file depends on rtnetlink/netlink attribute parsing, red-black trees, RCU, RTNL locking, blocking notifier chains, per-net operations, IPv4 FIB helpers, IPv6 route/nexthop helpers, lightweight tunnel encapsulation, neighbor reachability lookup, netdevice events, delayed work, per-CPU statistics, and route cache flushing.

## Integration points
FIB code calls the exported validation and selection helpers when routes reference nexthop objects. Hardware drivers register nexthop notifiers and report offload flags, per-bucket flags, resilient activity, and hardware stats. User space manages objects through RTM_NEWNEXTHOP, RTM_DELNEXTHOP, RTM_GETNEXTHOP, and RTM_GETNEXTHOPBUCKET messages. Network namespace setup and teardown are handled through `nexthop_net_ops`.

## Risks
This file has high concurrency risk: readers use RCU while writers rely on RTNL and, for resilient tables, delayed-work cancellation for writer exclusion. Replacement paths must roll back notifier-visible state on failure. Resilient bucket migration can be vetoed by hardware for idle replacements but forced replacements clear hardware flags on failure. Group constraints forbid nested multipath/resilient groups, mixed FDB status, invalid blackhole group use, and incompatible IPv4/IPv6 route references; violations should remain rejected consistently. The source snapshot also shows duplicated cleanup calls/comments in a few places, which is a review signal for generated or merged code quality even though this report does not modify source.

## Test and build signals
Build signals include successful compilation with IPv4, optional IPv6, lwtunnel, and rtnetlink support. Runtime tests should cover single IPv4/IPv6 nexthop creation, blackhole creation, FDB constraints, multipath weighted selection, resilient group bucket creation/dump/get, replacement with notifier veto and rollback, deletion while routes and groups reference objects, netdevice down/unregister/MTU events, hardware stats dump flags, namespace teardown, and netlink dump consistency sequence changes.
