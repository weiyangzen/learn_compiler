# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_switchdev.c

## Purpose
`icssg_switchdev.c` implements switchdev notifier handling for ICSSG switch mode. It translates Linux bridge STP state, bridge flags, FDB entries, VLAN objects, and MDB objects into ICSSG firmware port-state commands, FDB messages, VLAN table edits, and PVID updates.

## Important APIs and Data Structures
Exported APIs are `prueth_switchdev_register_notifiers()` and `prueth_switchdev_unregister_notifiers()`. The local `struct prueth_switchdev_event_work` carries deferred FDB work with a copied `switchdev_notifier_fdb_info`, target `prueth_emac`, and event.

Important handlers include `prueth_switchdev_attr_set()`, `prueth_switchdev_event()`, `prueth_switchdev_blocking_event()`, VLAN add/delete helpers, MDB add/delete helpers, FDB offload notification, and deferred `prueth_switchdev_event_work()`.

## Control Flow
Nonblocking switchdev events handle port attributes immediately through `switchdev_handle_port_attr_set()` or allocate work for FDB add/delete. Deferred FDB work runs under RTNL, ignores non-user-added entries and entries not matching the port MAC, then adds or deletes firmware FDB entries and reports successful offload back to switchdev.

Blocking events handle VLAN and MDB object add/delete synchronously. VLAN add computes host or physical port membership from `orig_dev`, filters CPU-port non-bridge entries and VIDs above 255, updates the shared VLAN table, and optionally sets PVID. VLAN delete clears membership, removes CPU-port FDB entries, and clears PVID if needed. MDB add looks up existing FDB membership, ORs in the target port, and writes the FDB. MDB delete removes only the target port and either updates remaining membership or deletes the entry.

Bridge attributes map forwarding/disabled/listening/blocking states to ICSSG port-state commands, and bridge flags currently accept only learning and multicast flood masks while programming multicast flooding.

## Dependencies
The file depends on Linux switchdev, bridge flags/VLAN/MDB object definitions, netdevice workqueues, RTNL locking, and ICSSG config helpers for port state, FDB, VLAN table, and PVID operations. It relies on `prueth_dev_check()` from the main driver to filter eligible running ICSSG switch-mode ports.

## Integration Points
The main driver registers these notifiers only when switch mode is supported. Bridge join/leave in `icssg_prueth.c` switches firmware modes and calls `switchdev_bridge_port_offload()`, after which this file receives bridge object and attribute notifications. Firmware programming is done through APIs in `icssg_config.c`.

## Risks
FDB work filters to entries equal to `emac->mac_addr`, which may intentionally limit static FDB handling but can surprise generic bridge offload expectations. VLAN IDs above 255 are silently ignored to match the driver's 8-bit firmware paths. `prueth_switchdev_attr_br_flags_set()` checks `mask` rather than `val`, so any mask containing `BR_MCAST_FLOOD` enables flooding regardless of requested value; this should be reviewed. Deferred work holds a netdev reference but assumes `emac` remains valid until work completes.

## Test and Build Signals
Runtime tests should include bridge port add/remove, STP transitions, multicast flood flag toggles, VLAN add/delete for access and trunk cases, PVID changes, host/CPU port VLAN entries, MDB add/delete with shared memberships, static FDB add/delete, and notifier unregister while no deferred work is pending.
