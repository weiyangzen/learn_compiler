# Research: sources/linux/net/core/page_pool_user.c

## Purpose
`page_pool_user.c` maintains the user-visible registry of page pools and implements generic-netlink handlers for page-pool information and stats. It also handles netdevice unregister transitions for pools linked to disappearing devices.

## Important APIs/Data Structures
- `static DEFINE_XARRAY_FLAGS(page_pools, XA_FLAGS_ALLOC1)` maps user ids to `struct page_pool`.
- `DEFINE_MUTEX(page_pools_lock)` protects the xarray, netdevice page-pool hlist, NAPI pointer, `slow.netdev`, and user metadata.
- `netdev_nl_page_pool_get_doit()` and `netdev_nl_page_pool_get_dumpit()` return pool identity, ifindex, NAPI id, inflight data, detach time, and memory-provider attributes.
- `netdev_nl_page_pool_stats_get_doit()` and `netdev_nl_page_pool_stats_get_dumpit()` return allocation/recycle counters when stats are enabled.
- `page_pool_list()`, `page_pool_detached()`, and `page_pool_unlist()` create, update, and remove registry entries and send multicast notifications.
- `page_pool_check_memory_provider()` verifies that a memory-provider binding has a matching page pool for the same device queue.
- `page_pool_netdevice_event()` moves pools to loopback or hides them on `NETDEV_UNREGISTER`.

## Control Flow
Lookup handlers lock `page_pools_lock`, load a pool by id, reject invisible or cross-netns pools, fill a reply, and unlock before replying. Dump handlers hold RTNL and `page_pools_lock`, walk netdevices in the request netns, and emit each listed pool. Fill functions use generated netlink attribute ids and cancel messages on `-EMSGSIZE`.

Pool listing allocates a cyclic id, initializes the user hlist node, links the pool into its netdevice when `slow.netdev` is set, and sends an add notification. Detach records boot-time seconds and sends a change notification. Unlist sends delete, erases the xarray id, and removes the hlist node. Device unregister either moves pools from a real netdevice to loopback as orphaned visible pools, or wipes loopback pools into invisible state with `NET_PTR_POISON`.

## Dependencies
This file depends on generated netdev netlink definitions, page-pool helpers and stats, netdevice notifier infrastructure, RTNL, xarray, hlist, network namespaces, busy-poll/NAPI ids, memory-provider netlink fill callbacks, and `page_pool_inflight()` from `page_pool.c`.

## Integration Points
`page_pool.c` calls `page_pool_list()` at create time, `page_pool_detached()` when destruction is deferred, and `page_pool_unlist()` at final destroy. `netdev-genl.c` shares the same generated generic-netlink family. `netdev_rx_queue.c` calls `page_pool_check_memory_provider()` to ensure memory-provider queue reconfiguration has a backing pool.

## Risks
Visibility state is subtle: normal, orphaned, and invisible pools differ by hlist membership and `slow.netdev` value. Lock ordering is documented as inside RTNL, and violations could deadlock with unregister paths. Stats handlers return `-EOPNOTSUPP` without `CONFIG_PAGE_POOL_STATS`, so userspace must handle feature absence. Moving pools to loopback preserves visibility but changes ifindex reporting rules.

## Test/Build Signals
Runtime signals include page-pool add/change/delete multicast notifications, dump output for normal and orphaned pools, stats get rejection when stats are disabled, correct inflight byte calculation, and proper hiding of loopback pools on loopback unregister. Build signal is `subsys_initcall(page_pool_user_init)` registering the netdevice notifier.
