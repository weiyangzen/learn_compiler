# Research: sources/linux/drivers/net/ethernet/ti/am65-cpsw-switchdev.c

## Purpose
- Implements switchdev offload handling for AM65 CPSW multi-port switch mode.
- Translates bridge attributes, VLAN/MDB objects, and FDB notifications into CPSW ALE programming.

## Important APIs/Data Structures
- `struct am65_cpsw_switchdev_event_work` carries deferred FDB add/delete work, copied FDB info, target CPSW port, and event type.
- Public APIs are `am65_cpsw_switchdev_register_notifiers()` and `am65_cpsw_switchdev_unregister_notifiers()`.
- Notifier blocks are `cpsw_switchdev_notifier` for atomic switchdev events and `cpsw_switchdev_bl_notifier` for blocking object/attribute events.
- Key helpers include `am65_cpsw_port_stp_state_set()`, `am65_cpsw_port_attr_set()`, `am65_cpsw_port_vlan_add()`, `am65_cpsw_port_vlan_del()`, `am65_cpsw_port_mdb_add()`, `am65_cpsw_port_mdb_del()`, and `am65_cpsw_switchdev_event_work()`.

## Control Flow
- Attribute handling maps bridge STP states to ALE port states and applies supported bridge flags. Pre-set validation accepts only `BR_LEARNING` and `BR_MCAST_FLOOD`, while the set path only actively programs multicast flooding.
- VLAN add computes whether the object targets the CPU/bridge master or external port, updates ALE VLAN membership/untagged/multicast masks, optionally adds a host unicast entry for CPU-port VLANs, and updates the PVID register when requested.
- VLAN delete removes the port from the ALE VLAN, optionally removes CPU-port unicast state, clears PVID if it matches, and removes the broadcast multicast entry for that VLAN.
- MDB add/delete maps bridge or external-port membership to ALE multicast add/delete calls.
- FDB add/delete events are copied under atomic context, queued to `system_long_wq`, processed under RTNL, and then programmed as ALE unicast entries. Local or non-user-added FDB entries are ignored.
- Successful FDB add notifies switchdev that the FDB entry is offloaded.

## Dependencies
- Includes Ethernet, bridge, netdevice, workqueue, and switchdev APIs.
- Depends on NUSS structures and helpers from `am65-cpsw-nuss.h`, compile-time switchdev wrappers from `am65-cpsw-switchdev.h`, and ALE programming from `cpsw_ale.h`.
- Relies on `am65_cpsw_port_dev_check()` to filter switchdev events to NUSS devices operating in switch mode.

## Integration Points
- Registered by `am65-cpsw-nuss.c` only for multi-port devices when switchdev support is reachable.
- Bridge upper tracking and devlink `switch_mode` live in the NUSS core; this file handles the switchdev details after ports are accepted into the bridge.
- ALE entries programmed here share the same ALE table initialized and cleared by NUSS open/stop and switch-mode transitions.

## Risks
- `am65_cpsw_switchdev_event()` computes `port = am65_ndev_to_port(ndev)` before checking `am65_cpsw_port_dev_check(ndev)` for non-attribute events; if switchdev calls this notifier for unrelated netdevs, that unchecked cast is risky.
- FDB work keeps the netdev alive with `dev_hold()` only after FDB address allocation succeeds; all allocation failure paths must avoid queuing incomplete work.
- Only a subset of bridge flags is handled. `BR_LEARNING` is accepted during pre-validation but not actively programmed in the bridge flag set helper.
- VLAN and MDB ALE state can race conceptually with NUSS switch-mode transitions, which clear/reinitialize ALE under RTNL.

## Test/Build Signals
- Build requires `CONFIG_TI_K3_AM65_CPSW_SWITCHDEV` and successful resolution of switchdev and ALE helpers.
- Runtime signals include notifier registration success, bridge port STP changes reflected in ALE port state, VLAN add/delete updating ALE and PVID, MDB add/delete updating multicast entries, user FDB entries becoming offloaded, and clean notifier unregister on driver removal.
