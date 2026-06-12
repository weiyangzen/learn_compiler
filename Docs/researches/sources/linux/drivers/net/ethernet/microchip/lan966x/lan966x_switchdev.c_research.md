# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_switchdev.c

## Purpose

`lan966x_switchdev.c` integrates LAN966x ports with the Linux switchdev and netdevice notifier frameworks. It manages bridge joins/leaves, bridge port attributes, VLAN and MDB object events, FDB notifications, STP state, flooding masks, learning state, multicast snooping, and restrictions around foreign interfaces and multiple LAN966x switch instances.

## Important APIs/Data Structures

- `lan966x_register_notifier_blocks()` and `lan966x_unregister_notifier_blocks()` install/remove netdevice, switchdev, and blocking switchdev notifier blocks.
- `lan966x_port_changeupper()` and `lan966x_port_prechangeupper()` process bridge and LAG upper-device transitions.
- `lan966x_port_stp_state_set()` updates learning and forwarding masks based on bridge STP state.
- `lan966x_update_fwd_mask()` writes per-source PGIDs used for bridge forwarding.
- `lan966x_port_attr_set()` handles switchdev attributes: bridge flags, pre-bridge flags, STP state, ageing time, VLAN filtering, and multicast disable state.
- `lan966x_handle_port_obj_add()` and `lan966x_handle_port_obj_del()` handle VLAN and MDB object changes.
- Notifier instances are `lan966x_netdevice_nb`, `lan966x_switchdev_nb`, and `lan966x_switchdev_blocking_nb`.

## Control Flow

Bridge flag handling toggles multicast, unicast, broadcast flood bits in PGID masks and updates learning enablement in `ANA_PORT_CFG`. Multicast snooping changes restore or clear MDB entries and redirects IGMP/MLD/control traffic to the CPU.

Bridge join first enforces a single bridge per switch instance, then calls `switchdev_bridge_port_offload()` with the LAN966x switchdev notifier blocks. It records the port in `bridge_mask`, stores the bridge device on first join, and enables learning plus all flood modes. Bridge leave reverses flags, clears the bridge mask, resets bridge pointer when empty, and returns VLAN behavior to host mode.

Netdevice events first distinguish LAN966x ports from foreign devices. Foreign bridge/LAG changes are inspected to prevent bridging LAN966x ports with unrelated interfaces or with ports from multiple LAN966x switch instances. LAN966x port events dispatch to prechange/changeupper handling or LAG lower-state handling.

Switchdev event callbacks use standard helpers to route port attribute and FDB events to LAN966x-specific handlers. Blocking switchdev events handle VLAN and MDB add/delete operations because those may sleep.

## Dependencies

- Kernel bridge and switchdev APIs from `<linux/if_bridge.h>` and `<net/switchdev.h>`.
- LAN966x helpers from other files: VLAN, MDB, FDB, MAC ageing, and LAG functions.
- Generated ANA register macros for PGID, CPU forwarding, and learning configuration.
- Driver state in `struct lan966x` and `struct lan966x_port`, including `bridge`, `bridge_mask`, `bridge_fwd_mask`, `mcast_ena`, `learn_ena`, and `bond`.

## Integration Points

- The Linux bridge calls into this file through switchdev/netdevice notifier events.
- VLAN add/delete objects are forwarded to `lan966x_vlan_port_add_vlan()`, `lan966x_vlan_cpu_add_vlan()`, and related delete/apply helpers.
- MDB objects are forwarded to `lan966x_handle_port_mdb_add()` and `lan966x_handle_port_mdb_del()`.
- FDB events are forwarded through `lan966x_handle_fdb()` with `lan966x_foreign_dev_check()` filtering.
- LAG integration is delegated to `lan966x_lag_*()` helpers during upper/lower state transitions.

## Risks

- Bridge offload policy is intentionally restrictive. Relaxing foreign-interface checks can break hardware forwarding assumptions and FDB ownership.
- `lan966x_update_fwd_mask()` must account for LAG member masks or bridged bonded ports can forward back to their own aggregation group.
- Learning enablement is the conjunction of bridge learning flag and STP learning/forwarding state; updating only one side causes unexpected FDB behavior.
- Multicast snooping toggles global MDB restore/clear behavior and per-port CPU forwarding, so partial failure or ordering mistakes can leak or drop multicast traffic.
- Prechange unoffload plus FDB workqueue flushing are important during bridge/LAG removal to avoid stale offloaded entries.

## Test/Build Signals

- Build signal: notifier callbacks must match kernel switchdev/netdevice signatures.
- Bridge tests should cover join/leave, STP blocking/learning/forwarding, ageing time, VLAN filtering, bridge flags, and one-bridge-per-switch restrictions.
- Negative tests should attempt bridging LAN966x ports with foreign devices and with different LAN966x instances.
- VLAN/MDB/FDB tests should verify hardware PGIDs, CPU VLAN membership, MDB restore/clear behavior, and FDB cleanup after unoffload.
