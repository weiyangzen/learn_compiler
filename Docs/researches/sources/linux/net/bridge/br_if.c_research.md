# Research: sources/linux/net/bridge/br_if.c

## Purpose
`br_if.c` implements bridge device and port lifecycle management: creating/deleting bridge netdevices, enslaving/releasing ports, managing bridge port objects, port promiscuity, MTU/headroom aggregation, carrier/STP transitions, backup ports, and local FDB setup.

## Important APIs and Data Structures
- Bridge lifecycle: `br_add_bridge()`, `br_del_bridge()`, and `br_dev_delete()`.
- Port lifecycle: `br_add_if()`, `br_del_if()`, `new_nbp()`, and `del_nbp()`.
- Port state/support helpers: `br_port_carrier_check()`, `br_manage_promisc()`, `nbp_backup_change()`, `br_port_flags_change()`, and `br_port_flag_is_set()`.
- MTU/features: `br_mtu_auto_adjust()` and `br_features_recompute()`.
- Key data structures are `struct net_bridge`, `struct net_bridge_port`, bridge port kobjects, and per-port RCU list membership.

## Control Flow
- `br_add_if()` validates the candidate device, allocates a `net_bridge_port`, enables all-multicast, creates sysfs objects, enables netpoll, registers the bridge RX handler, links the upper device, adds the port to `br->port_list`, syncs FDB/static filters, adjusts headroom, inserts local FDB entries, initializes VLAN state, enables STP if appropriate, emits link notifications, and recomputes MTU/features.
- Error handling in `br_add_if()` unwinds each setup stage in reverse order, including FDB sync, list membership, upper link, RX handler, netpoll, sysfs, multicast context, device references, and all-multicast.
- `br_del_if()` finds the bridge port, calls `del_nbp()`, recalculates bridge ID, adjusts MTU/features, and notifies address changes if needed.
- `del_nbp()` removes sysfs links, disables STP/MRP/CFM state, notifies link deletion, removes list membership, flushes VLANs/FDB entries, clears backup-port relationships, unlinks upper device, unregisters RX handler, removes multicast state, disables netpoll, and schedules RCU destruction.
- Promiscuity management depends on bridge promisc mode, VLAN filtering, unicast filter support, and auto-port counts.

## Dependencies
- Calls STP helpers, multicast helpers, VLAN initialization/flush helpers, MRP and CFM port cleanup, FDB local/static sync, sysfs helpers, netpoll, netdevice upper/lower APIs, switchdev deferred processing, and rtnetlink notifications.
- Uses `rtnl_lock()` expectations, `br->lock` for STP state, RCU list removal, kobjects, and netdevice reference tracking.

## Integration Points
- `br_ioctl.c` exposes `br_add_if()` and `br_del_if()` through legacy ioctls.
- `br_input.c` receives frames through RX handlers registered here via `br_get_rx_handler()`.
- `br_fdb.c` receives local address and static filter sync calls from port lifecycle changes.
- `br_mrp.c` is notified by `br_mrp_port_del()` when an MRP-aware port disappears.
- `br_mst.c` is uninitialized from bridge deletion.

## Risks
- Port add/remove ordering is critical because packet RX, upper-device linkage, sysfs visibility, and FDB/VLAN state become visible at different stages.
- Promiscuity and static FDB sync must stay paired; otherwise hardware unicast filters can miss bridge-local/static addresses.
- Backup-port reference counts are manual (`backup_redirected_cnt`) and must be cleared when ports are removed.
- Deleting a port while bridge forwarding is active relies on RCU delayed destruction and correct RX handler unregistration.

## Test and Build Signals
- Verify bridge creation/deletion, enslave/release success and failure paths, non-Ethernet and nested-bridge rejection, wireless `IFF_DONT_BRIDGE` rejection, and port removal under traffic.
- Runtime signals include correct `ip link` master state, sysfs bridge-port entries, local FDB entries, MTU auto-adjustment, feature recomputation, and carrier-triggered STP transitions.
- Config-sensitive paths include netpoll, sysfs, VLAN filtering, switchdev, MRP, CFM, and multicast snooping.
