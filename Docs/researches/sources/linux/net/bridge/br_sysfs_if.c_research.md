# Research: sources/linux/net/bridge/br_sysfs_if.c

## Purpose

`br_sysfs_if.c` implements the legacy sysfs interface for bridge port attributes. It creates per-port `brport` attributes under enslaved devices and symlinks them from the bridge's `brif` directory, allowing userspace to inspect and configure port STP state, costs, flags, timers, flushing, group forwarding mask, multicast flags, and backup port.

## Important APIs/Data Structures

Exported symbols are `brport_sysfs_ops`, `br_sysfs_addif()`, and `br_sysfs_renameif()`. The local `struct brport_attribute` extends `struct attribute` with typed show/store callbacks and raw string store callbacks. Macros `BRPORT_ATTR_RAW`, `BRPORT_ATTR`, and `BRPORT_ATTR_FLAG` generate attribute definitions.

Important helpers include `store_flag()` for boolean port flags with switchdev validation, `brport_show()`, `brport_store()`, `store_backup_port()`, `show_backup_port()`, and individual STP/timer/flag show/store functions. Attributes are collected in `brport_attrs[]`.

## Control Flow

`br_sysfs_addif()` creates a `bridge` symlink from the port kobject to the bridge device, creates each file in `brport_attrs[]`, records the current device name in `p->sysfs_name`, and creates a symlink from the bridge `brif` directory back to the port kobject. `br_sysfs_renameif()` updates that bridge-side symlink when the port netdevice is renamed.

Reads call `brport_show()`, resolve the containing `net_bridge_port`, and dispatch to the attribute show callback. Writes require `CAP_NET_ADMIN`, try to acquire RTNL, then either copy the raw buffer for string attributes or parse an unsigned long for numeric attributes. Mutations run under `p->br->lock`; successful writes emit `br_ifinfo_notify(RTM_NEWLINK, NULL, p)` and return the full byte count.

## Dependencies

The file depends on sysfs/kobject infrastructure, netdevice capabilities, RTNL, bridge STP setters, FDB deletion, backup-port changes, multicast port-router setters, switchdev port flag validation, timer reporting, and `br_private.h`. Multicast-specific attributes are compiled only under `CONFIG_BRIDGE_IGMP_SNOOPING`.

## Integration Points

This is the per-port counterpart to `br_sysfs_br.c` and exposes `/sys/class/net/<port>/brport/*` plus bridge `brif` symlinks. Netlink is the preferred modern management API, but these attributes remain compatibility surfaces. Switchdev integration occurs before committing offloadable flag changes. STP integration is direct through path cost and priority setters and timer/status show functions.

## Risks

Sysfs writes mutate bridge state under both RTNL and `br->lock`; missing either would race with port deletion or STP changes. `store_flag()` must roll through switchdev before committing flags, otherwise hardware and software state can diverge. Raw backup-port writes modify the copied buffer in place and rely on RTNL-protected device lookup by name. The file creation path does not unwind already created per-port files if a later file creation fails, so callers must handle partial setup carefully.

## Test/Build Signals

Runtime tests should enslave a port and verify `brport` files and `brif` symlinks are created, renamed, and removed by lifecycle code. Attribute tests should read STP IDs, timers, state, and flags; write path cost, priority, hairpin, guard, root block, learning, flood flags, group forwarding mask, flush, multicast router/fast-leave/to-unicast where configured, and backup port. Permission and RTNL contention paths should return `-EPERM` or restart as expected.

