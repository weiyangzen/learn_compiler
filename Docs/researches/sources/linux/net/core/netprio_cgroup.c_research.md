# Research: sources/linux/net/core/netprio_cgroup.c

## Purpose
`netprio_cgroup.c` implements the legacy `net_prio` cgroup controller. It maps each cgroup CSS id to a per-netdevice skb priority and updates sockets when tasks attach to the cgroup.

## Important APIs/Data Structures
- `struct netprio_map` is stored on `dev->priomap` and indexed by `css->id`.
- `extend_netdev_table()` grows a device's priority map under RTNL.
- `netprio_prio()` reads the priority for a cgroup/device pair under RCU or RTNL.
- `netprio_set_prio()` sets a priority and grows the map when needed.
- `cgrp_css_alloc()`, `cgrp_css_online()`, and `cgrp_css_free()` implement cgroup subsystem lifecycle.
- `read_prioidx()`, `read_priomap()`, and `write_priomap()` implement legacy cgroup files.
- `net_prio_attach()` updates open sockets for tasks moved into the cgroup.
- `netprio_device_event()` frees a device's map on `NETDEV_UNREGISTER`.

## Control Flow
When a CSS comes online, it inherits priorities from its parent for every device in `init_net`, growing each device map as required. Reads enumerate current devices and print priority pairs. Writes parse "`ifname prio`", acquire the target device, and update its map under RTNL. On task attach, each task's file table is scanned and socket cgroup priority ids are updated. Device unregister clears the RCU pointer and frees the old map after a grace period.

## Dependencies
The file depends on cgroup core, netdevice iteration in `init_net`, RTNL locking, RCU map replacement, socket cgroup data, and `iterate_fd()` over task file tables.

## Integration Points
The controller is registered through `struct cgroup_subsys net_prio_cgrp_subsys` with legacy cftypes `prioidx` and `ifpriomap`. Networking transmit paths can consult socket cgroup priority data populated by this subsystem. A netdevice notifier is registered at `subsys_initcall()` time to clean per-device state.

## Risks
The subsystem is tied to `init_net` for priority maps, so namespace behavior is intentionally limited. Map growth uses power-of-two allocation and can fail under memory pressure for nonzero priority writes or inherited parent state. CSS ids above `USHRT_MAX` are rejected. Attach-time file iteration updates existing sockets but relies on locking each task while scanning file descriptors.

## Test/Build Signals
Build signals include the `net_prio_cgrp_subsys` definition and notifier init. Runtime signals include readable `prioidx`, correct `ifpriomap` output, successful writes under RTNL, inherited priorities for child cgroups, updated socket priority ids after task attach, and RCU cleanup on device unregister.
