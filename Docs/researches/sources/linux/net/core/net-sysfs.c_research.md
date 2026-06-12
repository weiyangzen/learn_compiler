# Research: sources/linux/net/core/net-sysfs.c

## Purpose

`net-sysfs.c` implements `/sys/class/net` integration for network devices. It defines the `net` device class, per-device attributes, statistics groups, RX/TX queue kobjects, RPS/XPS/BQL sysfs controls, network namespace sysfs namespace operations, kobject lifecycle, uevents, and sysfs ownership updates.

## Important APIs/Data Structures

- `net_class` is the device class for `struct net_device` objects.
- `net_ns_type_operations` maps sysfs kobject namespace behavior to network namespaces.
- `netdev_register_kobject()` and `netdev_unregister_kobject()` publish and remove a device from sysfs.
- `netdev_change_owner()` updates device and queue sysfs uid/gid after namespace migration.
- Device attributes include identity, address, link state, carrier, MTU, flags, queue length, GRO/NAPI settings, alias, group, proto-down, physical port data, and threaded NAPI mode.
- `netstat_group` exposes `struct rtnl_link_stats64` counters under `statistics/`.
- RX queue kobjects expose RPS attributes when enabled and optional driver-provided RX queue groups.
- TX queue kobjects expose timeout, traffic class, XPS CPU/RXQ maps, TX maxrate, and BQL attributes when enabled.

## Control Flow

Attribute reads either use RCU and `dev_isalive()` for simple values or `sysfs_rtnl_lock()` for operations that must synchronize with RTNL and device unregistration. `sysfs_rtnl_lock()` breaks kernfs active protection while acquiring RTNL to avoid ABBA deadlocks with unregister paths, then verifies the device is still alive.

Attribute writes validate capabilities in the device's owning namespace or with global `CAP_NET_ADMIN`, parse user input, lock with RTNL or the per-device netdev lock, call the relevant setter, and return the original byte count on success.

Device registration initializes the embedded `struct device`, assigns `net_class`, attaches attribute groups, calls `device_add()`, creates the `queues` kset, adds RX and TX queue kobjects, and enables runtime PM memalloc-noio behavior. Unregistration suppresses uevents for dead namespaces, holds the device kobject, removes queue kobjects, disables PM behavior, and calls `device_del()`.

Queue update helpers add kobjects for new RX/TX queues and remove kobjects for queues no longer visible. Release callbacks clear the embedded kobject memory and drop the queue's netdevice reference.

## Dependencies

The file depends on sysfs/kobject/device core, RTNL, netdevice state and operations, network namespace ownership helpers, ethtool link settings, linkwatch, runtime PM, Open Firmware matching, RPS, XPS, BQL, CPU masks, housekeeping masks, and feature conditionals such as `CONFIG_SYSFS`, `CONFIG_RPS`, `CONFIG_XPS`, `CONFIG_BQL`, `CONFIG_CFG80211`, and `CONFIG_WIRELESS_EXT`.

## Integration Points

Netdevice registration paths call the exported kobject helpers declared in `net-sysfs.h`. User space consumes `/sys/class/net/<ifname>` attributes and queue directories. Device drivers can provide physical port operations, carrier-change hooks, TX maxrate hooks, device-specific sysfs groups, and RX queue groups. Namespace migration code calls `netdev_change_owner()` so sysfs ownership reflects the target user namespace. OF users can find netdevices with `of_find_net_device_by_node()`.

## Risks

Sysfs access races with device unregistration, making `sysfs_rtnl_lock()` and reference handling critical. Queue kobjects can be re-added before old references drain; the implementation returns `-EAGAIN` and warns in that rare case. RPS/XPS/BQL writes mutate hot-path steering and queue-limit state, so validation of masks, table sizes, and permissions matters. Attribute formats are user-visible ABI, and namespace ownership changes must be consistent across the device and all queues.

## Test/Build Signals

Build coverage should include sysfs disabled, RPS/XPS/BQL combinations, wireless attributes, and OF support. Runtime validation includes device add/remove producing `/sys/class/net` entries, queue resize updates under `queues/`, carrier/MTU/flags writes matching ioctl behavior, RPS/XPS mask parsing, BQL attribute visibility on queueing devices, uevent contents containing `INTERFACE` and `IFINDEX`, and ownership changes when devices move between namespaces.
