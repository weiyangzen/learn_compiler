# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_vlan.c

## Purpose
This file owns LAN966x VLAN table membership and per-port VLAN behavior. It programs hardware VLAN masks, maintains CPU VLAN membership bookkeeping, applies ingress and egress VLAN settings to ports, and coordinates VLAN changes with FDB/MDB entries.

## Important APIs/Data Structures
- `lan966x->vlan_mask[vid]` is the hardware membership shadow for each VLAN.
- `lan966x->cpu_vlan_mask` records VLANs requested by the CPU/bridge side even when no front port currently needs CPU membership.
- `port->pvid`, `port->vid`, and `port->vlan_aware` drive ingress classification and egress tagging.
- Public helpers include `lan966x_vlan_port_add_vlan()`, `lan966x_vlan_port_del_vlan()`, `lan966x_vlan_cpu_add_vlan()`, `lan966x_vlan_cpu_del_vlan()`, `lan966x_vlan_port_apply()`, and `lan966x_vlan_init()`.

## Control Flow
`lan966x_vlan_init()` clears the hardware table, initializes every VLAN mask to empty, then installs default host and unaware VLAN masks that include all physical ports plus the CPU port. It configures the CPU port as VLAN aware and clears per-front-port rewrite state.

When a VLAN is added to a front port, the code first decides whether CPU membership and FDB/MDB entries must be installed, updates the port PVID/native VID state, writes the VLAN mask, and reapplies the port register configuration. Deletion removes the port from the mask, reapplies the port, and removes CPU membership plus FDB/MDB entries if no front ports remain in that VLAN.

## Dependencies
- LAN966x register macros and helpers from `lan966x_main.h`.
- VLAN constants such as `VLAN_N_VID`, `HOST_PVID`, `UNAWARE_PVID`, and `CPU_PORT`.
- FDB/MDB helpers `lan966x_fdb_write_entries()`, `lan966x_fdb_erase_entries()`, `lan966x_mdb_write_entries()`, and `lan966x_mdb_erase_entries()`.
- Kernel polling through `readx_poll_timeout()`.

## Integration Points
- Bridge VLAN and switchdev code call the port and CPU add/delete helpers.
- MAC table and multicast database programming depends on CPU VLAN membership decisions here.
- Port apply writes analyzer, device MAC tag, drop, rewriter tag, and rewriter port VLAN registers, so it is the bridge between software VLAN state and packet parser/rewriter behavior.

## Risks
- `lan966x_vlan_set_mask()` logs timeout failures but does not return an error to callers, so higher layers may believe a VLAN update succeeded.
- Only one untagged/native VLAN is allowed per port; attempts to add a second return `-EBUSY`.
- CPU membership is deliberately delayed until a front port exists, which reduces unwanted flooding but makes CPU reachability depend on correct shadow-mask state.
- Dropping untagged and priority-tagged frames when a VLAN-aware port has no PVID can surprise callers if bridge configuration is incomplete.

## Test/Build Signals
- Build signal is normal LAN966x driver compilation.
- Runtime tests should cover adding/deleting bridge VLANs, changing PVID/native VLANs, removing the last port from a VLAN, and CPU/bridge VLAN membership.
- Packet tests should verify untagged ingress classification, tagged ingress, egress untagging, CPU delivery, FDB/MDB retention, and default host/unaware VLAN behavior.
