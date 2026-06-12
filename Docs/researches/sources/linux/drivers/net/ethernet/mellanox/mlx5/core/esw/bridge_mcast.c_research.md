# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge_mcast.c

## Purpose
This file implements multicast bridge offload for mlx5 E-Switch bridges, including MDB membership tracking, per-port multicast tables, VLAN multicast pop rules, and global IGMP/MLD trap-to-skip rules.

## Important APIs/Data Structures
- MDB lifecycle: `mlx5_esw_bridge_mdb_init()`, `_cleanup()`, `_flush()`.
- Membership APIs: `mlx5_esw_bridge_port_mdb_attach()`, `_detach()`, `_vlan_flush()`.
- Port multicast lifecycle: `mlx5_esw_bridge_port_mcast_init()` / `_cleanup()`.
- VLAN multicast lifecycle: `mlx5_esw_bridge_vlan_mcast_init()` / `_cleanup()`.
- Bridge multicast enable/disable: `mlx5_esw_bridge_mcast_enable()` / `_disable()`.
- `struct mlx5_esw_bridge_mdb_entry` maps multicast MAC/VLAN keys to an xarray of bridge ports and a shared egress rule.

## Control Flow
Enabling multicast first creates global ingress IGMP/MLD flow groups and flows if no bridge has done so, sets the bridge multicast flag, then initializes multicast tables/groups/flows for each port on the bridge. Port initialization creates a per-port multicast flow table, filter/VLAN/QinQ/fwd groups, a source-port filter flow, a default vport forwarding flow, and VLAN multicast flows for existing untagged VLANs. MDB attach creates or finds an MDB entry, inserts the port into the entry, then replaces the egress multicast rule with one forwarding to all member ports' multicast tables. Detach removes the port, deletes the entry when empty, or reprograms the shared rule.

## Dependencies
- Uses bridge private structures, devcom peer lookup, mlx5 flow tables/groups/rules, hairpin flags, metadata registers, and VLAN protocol matching.
- Uses trace events from `bridge_tracepoint.h`.
- Global IGMP/MLD support depends on hardware ICMPv6 flex-parser capability for MLD.

## Integration Points
- `bridge.c` calls multicast enable/disable when bridge multicast setting changes.
- VLAN creation in `bridge.c` calls VLAN multicast init for untagged VLANs.
- MDB add/delete public wrappers in `bridge.c` delegate to attach/detach here.
- Peer ports use devcom owner lookup to create filter flows against the peer eswitch metadata.

## Risks
- Several functions are named `brige` rather than `bridge`; harmless for C symbols but easy to miss in searches.
- Per-MDB offload replacement deletes the old egress handle before checking the new handle, which can temporarily remove offload on failure.
- Global ingress multicast state is shared across bridges and disabled only when all bridge multicast flags are clear.
- MLD group creation can return `NULL` when ICMPv6 parsing is unsupported; flow creation must handle that optional state.
- Multicast offload requires multiple firmware capabilities checked in `bridge.c`; missing capability returns `-EOPNOTSUPP`.

## Test/Build Signals
- Test bridge multicast enable/disable, MDB add/remove, multiple ports per MDB, VLAN-filtered MDBs, and peer ports.
- Validate IGMP and MLD control traffic reaches software when multicast snooping is enabled.
- Runtime warnings from MDB attach/offload and global multicast flow creation indicate hardware programming failures.
