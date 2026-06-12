# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_switchdev.c

## Purpose
Implements Sparx5 switchdev and netdevice notifier handling for bridge offload, FDB updates, VLAN objects, MDB objects, multicast router state, bridge flags, STP state, and ageing time.

## Important APIs/Data Structures
Public APIs are `sparx5_register_notifier_blocks()` and `sparx5_unregister_notifier_blocks()`. Internal state uses `sparx5_owq`, `struct sparx5_switchdev_event_work`, `sparx5->bridge_mask`, `bridge_fwd_mask`, `bridge_lrn_mask`, `hw_bridge_dev`, and `struct sparx5_mdb_entry`.

## Control Flow
Netdevice events handle bridge join/leave and standalone MAC learning on up/down. Bridge join enforces a single hardware bridge, offloads the bridge port, removes standalone CPU MAC entry, disables unneeded multicast CPU copies, and enables flooding. Switchdev attr events set bridge flags, STP learning/forwarding masks, ageing time, VLAN filtering, and mrouter state. FDB events are deferred to an ordered workqueue, where entries are added to or removed from the MACT. Blocking object events synchronously add/delete VLAN and MDB state.

## Dependencies
Depends on bridge and switchdev APIs, Sparx5 MACT helpers, VLAN helpers, PGID allocation/update/clear helpers, multicast sync helpers, and register access for PGID CPU copy.

## Integration Points
Used by driver probe/remove to register notifiers. It coordinates with `sparx5_netdev.c` for device identity, `sparx5_pgid.c` for multicast PGIDs, and bridge/VLAN/MACT code outside this subset.

## Risks
The driver supports only one offloaded bridge. FDB work holds a dev reference and allocates address memory in atomic context; unwind must free both. MDB and mrouter state require careful locking with `mdb_lock` because port masks and hardware PGIDs must stay consistent.

## Test/Build Signals
Runtime signals include `bridge vlan`, FDB add/delete, MDB join/leave, mrouter toggles, STP state changes, flooding flags, and bridge leave returning standalone CPU MAC behavior. Build signals are notifier callback and switchdev object API compatibility.
