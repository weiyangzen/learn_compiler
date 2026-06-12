# Research: sources/linux/drivers/net/ethernet/ti/cpsw_switchdev.c

## Purpose
`cpsw_switchdev.c` implements switchdev offload handling for CPSW switch-mode ports. It translates bridge STP state, bridge port flags, VLAN objects, MDB objects, and FDB add/delete notifications into ALE programming and registers the required switchdev notifier blocks.

## Important APIs/Data Structures
- `struct cpsw_switchdev_event_work` defers FDB add/delete handling to process context and stores copied FDB info, target CPSW port state, and event type.
- `cpsw_port_stp_state_set` maps bridge STP states to ALE port states.
- `cpsw_get_pvid` and `cpsw_set_pvid` read/write host or slave port VLAN/PVID registers.
- VLAN helpers `cpsw_port_vlan_add`, `cpsw_port_vlan_del`, and `cpsw_port_vlans_add` program ALE VLAN membership and PVID state.
- MDB helpers add/delete multicast ALE entries for bridge MDB objects.
- Exported notifier functions are `cpsw_switchdev_register_notifiers` and `cpsw_switchdev_unregister_notifiers`.

## Control Flow
- Non-blocking switchdev notifier handles port attribute sets immediately through `switchdev_handle_port_attr_set`; for FDB add/delete it copies the event, holds the netdev, and queues work on `system_long_wq`.
- Deferred FDB work runs under RTNL, ignores non-user or local entries, maps entries equal to the port MAC to host port, adds/deletes ALE unicast entries, notifies switchdev when an FDB is offloaded, then frees copied memory and drops the netdev reference.
- Blocking switchdev notifier handles object add/delete and attribute set events synchronously through switchdev helper dispatch.
- VLAN add computes whether the object targets the CPU bridge master or a physical port, updates ALE VLAN masks, optionally adds host unicast entries, and updates PVID when requested.
- Bridge multicast flood flag updates toggle unregistered multicast flooding across VLAN entries.

## Dependencies
- Depends on Linux bridge, switchdev, netdevice, workqueue, and Ethernet helpers.
- Uses `cpsw_port_dev_check` from `cpsw_new.c` to restrict handling to CPSW switch-mode ports.
- Programs hardware through ALE APIs from `cpsw_ale.h` and register helpers/constants from `cpsw_priv.h`.

## Integration Points
- `cpsw_new.c` calls `cpsw_switchdev_register_notifiers` during probe and unregisters during remove.
- Bridge upper-link handling in `cpsw_new.c` establishes `br_members`; this file handles the subsequent switchdev objects and attrs for those ports.
- ALE VLAN/FDB/MDB state programmed here affects RX forwarding and `offload_fwd_mark` behavior in `cpsw_new.c`.
- STP state changes directly control ALE forwarding state per port.

## Risks
- FDB events are copied under atomic context; allocation failure returns `NOTIFY_BAD` and drops the offload event.
- Deferred FDB work assumes the held netdev and copied address remain sufficient context after topology changes.
- PVID writes use raw port VLAN registers and must match CPSW version-specific offsets.
- Only `BR_LEARNING` and `BR_MCAST_FLOOD` are allowed in pre-set validation; unsupported bridge flags return errors.
- CPU-port and physical-port VLAN semantics differ; mistakes can leak traffic to the host or omit required host membership.

## Test/Build Signals
- Build with switchdev and bridge VLAN filtering support.
- Runtime tests should cover bridge enslave, STP state transitions, multicast flood flag toggles, VLAN add/delete including PVID/untagged/CPU-port cases, MDB add/delete, and user static FDB add/delete.
- Check that switchdev reports FDB entries as offloaded after successful ALE programming.
