# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge.c

## Purpose
This file implements mlx5 E-Switch bridge offload for unicast FDB, VLAN handling, per-bridge egress tables, global ingress tables, port linkage, ageing, and switchdev notifications.

## Important APIs/Data Structures
- Public bridge API: `mlx5_esw_bridge_init()`, `_cleanup()`, vport link/unlink, peer link/unlink, VLAN add/del, FDB create/remove/update/mark, bridge attribute setters, MDB add/del.
- `struct mlx5_esw_bridge_offloads` owns global ingress/skip tables, bridge list, port xarray, and debugfs root.
- `struct mlx5_esw_bridge` owns one Linux bridge instance: FDB/MDB hashes/lists, per-bridge egress table/groups, ageing time, flags, VLAN protocol.
- `struct mlx5_esw_bridge_port`, `struct mlx5_esw_bridge_vlan`, and `struct mlx5_esw_bridge_fdb_entry` model attached vports, VLAN state, and unicast offload rules.
- Flow objects include ingress FDB flows, egress destination flows, optional filter flows, VLAN packet reformat/modify-header objects, counters, and miss flows.

## Control Flow
The first linked bridge creates the shared ingress and skip tables. Each bridge creates its own egress table and FDB/MDB hashes. Vport linking creates a bridge port in the offloads xarray and references the bridge. FDB creation looks up VLAN metadata if VLAN filtering is enabled, replaces any existing entry, creates an ingress counted flow, optional ingress filter flow, egress destination flow, inserts the entry into the rhashtable/list, then notifies switchdev. Periodic update queries counters for dynamic entries, refreshes active entries, and ages inactive entries. VLAN changes flush dependent FDB/MDB state and create push/pop reformat objects as needed. Bridge cleanup flushes ports, FDBs, VLANs, multicast state, debugfs, and flow tables.

## Dependencies
- Uses Linux switchdev/netdevice notifiers and FDB notification events.
- Uses mlx5 FDB flow namespace, flow tables/groups/rules, counters, packet reformat, modify-header, metadata registers, and devcom peers.
- Uses `bridge_mcast.c` for MDB/multicast functions and `bridge_debugfs.c` for observability.
- Uses `bridge_tracepoint.h` trace events.

## Integration Points
- Switchdev bridge code calls the exported functions through mlx5 eswitch bridge offload plumbing.
- Peer bridge offload uses devcom and merged-eswitch capability to program rules against the owner eswitch.
- MDB public wrappers delegate multicast membership work to `bridge_mcast.c`.
- Debugfs shows bridge FDB state under the eswitch debugfs root.

## Risks
- Refcounting is manual; `mlx5_esw_bridge_vport_cleanup()` calls `mlx5_esw_bridge_put()` twice, so link/get/put pairing must remain exact.
- VLAN filtering/protocol changes flush FDB/MDB entries and can fail to recreate VLAN push/pop actions; the current setter does not propagate recreate errors.
- Hardware capability-dependent reformat/miss-flow paths may be skipped, altering VLAN pop behavior.
- FDB replacement deletes the old entry before new offload fully succeeds.
- Peer flows depend on devcom peer discovery and owner matching; failures silently skip offload by returning errors to callers that often ignore them.

## Test/Build Signals
- Build with mlx5 eswitch offloads, switchdev, bridge VLAN filtering, and merged-eswitch configurations.
- Functional tests should cover bridge port link/unlink, dynamic and static FDB entries, ageing refresh, VLAN PVID/untagged behavior, peer ports, and VLAN protocol changes.
- Runtime warnings around flow group/table creation and switchdev notifications are important diagnostics.
