# Research: sources/linux/drivers/net/ethernet/rocker/rocker_ofdpa.c

## Purpose
`rocker_ofdpa.c` implements the OF-DPA-like Rocker "world" used by `rocker_main.c`. It translates bridge, VLAN, FDB, STP, neighbor, and IPv4 FIB state into Rocker OF-DPA flow-table and group-table commands, while maintaining software mirrors of programmed objects.

## Important APIs/Data Structures
- `struct rocker_world_ops rocker_ofdpa_ops` is the exported integration surface for `rocker_main.c`.
- `struct ofdpa` holds global per-device state: flow/group/FDB/internal-VLAN/neighbor hash tables, locks, FDB cleanup timer, aging state, and FIB abort state.
- `struct ofdpa_port` holds per-port state: backing `rocker_port`, physical port number, bridge/OVS master, internal VLAN, STP state, bridge flags, aging time, active control flows, and VLAN bitmap.
- `struct ofdpa_flow_tbl_entry` and `struct ofdpa_flow_tbl_key` model OF-DPA table entries for ingress port, VLAN, termination MAC, unicast routing, bridging, and ACL tables.
- `struct ofdpa_group_tbl_entry` models L2 interface, L2 rewrite/fanout, L2 flood/multicast, and L3 unicast groups.
- FDB, internal VLAN, and neighbor tables are tracked by `ofdpa_fdb_tbl_entry`, `ofdpa_internal_vlan_tbl_entry`, and `ofdpa_neigh_tbl_entry`.

## Control Flow
Initialization creates hash tables, spinlocks, the FDB cleanup timer, and default bridge aging time. Port pre-init attaches OF-DPA private state to the Rocker port. Port init enables learning, installs the ingress table entry, allocates an internal VLAN ID keyed by the netdev ifindex, and adds the untagged VLAN.

Flow and group programming follows a common pattern: allocate an entry, fill a key or group ID, choose add/modify/delete based on software table lookup and flags, update the software hash table under a spinlock, then call `rocker_cmd_exec()` with a TLV prepare callback. Command builders serialize OF-DPA fields into nested Rocker TLVs, selecting table-specific or group-type-specific attributes.

VLAN/STP/forwarding changes drive multiple tables. Adding a VLAN updates the port VLAN bitmap, installs control-plane flows, creates L2 interface and CPU groups, refreshes the VLAN flood group, and installs a VLAN table entry. STP changes compute the wanted control flows, add/remove them across all VLANs, flush learned FDB entries when needed, and toggle forwarding through L2 interface groups.

FDB learning maintains a software FDB table, programs/removes bridging flows, and reports learned entries to the bridge through switchdev notifier work. A timer ages learned entries and removes stale hardware/software entries. Neighbor and FIB events maintain neighbor indices, L3 unicast groups, /32 neighbor routes, and offloaded IPv4 unicast routes. Unsupported FIB conditions or route programming failures can trigger `ofdpa_fib4_abort()`, removing route offload state.

## Dependencies
The file depends on kernel hash tables, spinlocks, CRC32, netdevice, VLAN, bridge, switchdev, IPv4 FIB, nexthop, neighbor/ARP, and Rocker TLV/command APIs. It calls `rocker_cmd_exec()`, `rocker_port_set_learning()`, and `rocker_port_dev_lower_find()` from the Rocker core. It uses OF-DPA table/group constants from Rocker headers and standard bridge/STP constants.

## Integration Points
`rocker_ofdpa_ops` plugs into `rocker_main.c` world dispatch for device init/fini, port lifecycle, switchdev attributes/objects, master link changes, neighbor updates, learned MAC events, and IPv4 FIB add/delete/abort. The module sends hardware commands exclusively through Rocker command descriptors and TLV builders. It reports learned FDB additions/removals back to the bridge with switchdev notifiers.

## Risks
The software hash tables and hardware state can diverge if `rocker_cmd_exec()` fails after the hash table has been updated. Some operations use nowait flags, so errors may be deferred or unavailable. FDB cleanup calls programming helpers while holding the FDB spinlock path, making GFP/locking context important. Internal VLAN exhaustion returns VLAN ID zero, which overlaps untagged semantics and can cascade into incorrect programming. ECMP and nexthop objects are not supported, and FIB abort disables later route offloads. Several comments mark unimplemented details such as VLAN flags and ECMP.

## Test/Build Signals
Build signals include references to `rocker_ofdpa_ops` from `rocker_main.c` and correct availability of Rocker OF-DPA constants. Runtime validation should exercise bridge join/leave, VLAN add/delete, STP transitions, FDB add/delete/learning/aging, OVS master changes, ARP neighbor updates, and IPv4 route add/delete. Useful signals are switchdev offload notifications, route `RTNH_F_OFFLOAD`, Rocker command errors, FDB aging behavior, and `fib_aborted` behavior after unsupported FIB events.
