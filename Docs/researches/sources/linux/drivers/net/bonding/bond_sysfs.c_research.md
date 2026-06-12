# Research: sources/linux/drivers/net/bonding/bond_sysfs.c

## Purpose
This file exposes bonding configuration and status through sysfs. It provides the namespace-scoped `/sys/class/net/bonding_masters` class attribute for creating/deleting bond devices and the per-bond `bonding/` attribute group for reading and writing bond options.

## Important APIs/data structures
`bonding_store_bonds()` and `bonding_show_bonds()` implement the global masters control. `bonding_sysfs_store_option()` is the generic per-option write path; it resolves an attribute name with `bond_opt_get_by_name()` and delegates to `bond_opt_tryset_rtnl()`.

The file defines many `DEVICE_ATTR()` entries, including `slaves`, `mode`, `xmit_hash_policy`, `arp_validate`, `arp_interval`, `arp_ip_target`, `miimon`, `primary`, `active_slave`, `queue_id`, `ad_*`, `tlb_dynamic_lb`, and `packets_per_slave`. `per_bond_attrs[]` and `bonding_group` collect them.

## Control flow
Writes to `bonding_masters` expect `+ifname` or `-ifname`; creation calls `bond_create()`, deletion finds the bond under RTNL and calls `unregister_netdevice()`. Per-bond writes copy the userspace buffer, lookup the matching bond option, then run the central option setter path.

Reads format current state directly from `struct bonding` and `struct bond_params`, using RCU where slave pointers or slave lists are traversed. 802.3ad read-only attributes query active aggregator info, with several sensitive fields hidden unless the caller has `CAP_NET_ADMIN`.

## Dependencies
The file depends on sysfs, netdevice class attributes, RTNL, RCU, net namespaces, bonding core option APIs, and 802.3ad helpers. It assumes the names of sysfs attributes match the option names in `bond_options.c` for writable options.

## Integration points
`bond_create_sysfs()` and `bond_destroy_sysfs()` manage the global `bonding_masters` file per network namespace. `bond_prepare_sysfs_group()` attaches the per-bond attribute group to `bond->dev->sysfs_groups[0]` before device registration. The generic store path is tightly integrated with `bond_options.c`.

## Risks
Sysfs files are long-standing userspace ABI, so attribute names, formatting, and command grammar are compatibility-sensitive. Because writes may manipulate slaves, timers, mode, and live carrier state, RTNL acquisition and restartable syscall behavior matter. List outputs must stay within `PAGE_SIZE`; the code emits `++more++` when truncated.

## Test/build signals
Build coverage requires bonding sysfs symbols and option declarations to match. Runtime checks should create/delete bonds through `bonding_masters`, write each writable attribute, verify dependency errors for up devices or populated bonds, inspect truncation behavior with many slaves, and compare readbacks against `/proc/net/bonding` and netlink state.
