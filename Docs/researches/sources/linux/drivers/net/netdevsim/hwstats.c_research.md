# Research: sources/linux/drivers/net/netdevsim/hwstats.c

## Purpose
This file simulates netdevice offload extended statistics for netdevsim. It lets tests enable L3 hardware stats for arbitrary ifindexes, periodically accumulates fake counters, handles netdevice offload xstats notifications, and exposes debugfs controls for enable, disable, and fail-next-enable.

## Important APIs/Data Structures
The public API is `nsim_dev_hwstats_init` and `nsim_dev_hwstats_exit`. `struct nsim_dev_hwstats` owns the debugfs directories, L3 device list, list mutex, netdevice notifier, and delayed traffic work. `struct nsim_dev_hwstats_netdev` holds the referenced netdev, accumulated `rtnl_hw_stats64`, enabled state, and failure flag.

## Control Flow
Initialization registers a per-net namespace netdevice notifier, builds `hwstats/l3/` debugfs files, and starts delayed work. Debugfs writes parse an ifindex and add/remove/mark a tracked netdev under RTNL and the list mutex. The delayed work bumps fake packet and byte counters for enabled entries every 100 ms. Netdevice notifier events enable, disable, report-used, report-delta, or unregister a tracked entry. Delta reporting pushes accumulated stats and clears them.

## Dependencies
The implementation uses netdevice notifier APIs, offload xstats helpers, RTNL locking, debugfs auxiliary file data, delayed work, mutexes, net namespace lookup, and netdev reference management.

## Integration Points
`nsim_dev` embeds `struct nsim_dev_hwstats` and invokes lifecycle APIs. Any netdev in the same namespace can be tracked by writing its ifindex. Kernel offload stats users interact through standard `NETDEV_OFFLOAD_XSTATS_*` notifier events and `rtnl_offload_xstats_notify`.

## Risks
Tracked netdev references must be dropped on disable, unregister, and device teardown. Lock ordering crosses RTNL and `hwsdev_list_lock`, so future changes must preserve the established order. The delayed work continuously reschedules itself until canceled. A stale ifindex after unregister must not leave a dangling `net_device *`.

## Test/Build Signals
Tests should enable an ifindex, request offload stats, observe counters increasing and delta reset, disable the ifindex, exercise `fail_next_enable`, unregister a tracked device, and remove netdevsim while the delayed worker is active. Build signals include netdevice offload xstats and debugfs support.
