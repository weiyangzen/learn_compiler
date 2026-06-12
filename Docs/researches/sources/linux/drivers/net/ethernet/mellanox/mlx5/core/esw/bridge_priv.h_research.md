# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge_priv.h

## Purpose
This private header defines the internal bridge offload table layout, flags, state structures, and private cross-file APIs for mlx5 E-Switch bridge offload.

## Important APIs/Data Structures
- Table size/index macros define ingress, egress, skip, and multicast FDB table partitioning; static assertions validate expected total sizes.
- Flags model bridge VLAN filtering/multicast state, FDB entry origin/deletion/peer state, and peer bridge ports.
- `struct mlx5_esw_bridge_fdb_entry`, `mlx5_esw_bridge_mdb_entry`, `mlx5_esw_bridge_vlan`, `mlx5_esw_bridge_port`, and `mlx5_esw_bridge` are the core private state types.
- Private APIs expose table creation, port key calculation, multicast/MDB lifecycle, and debugfs helpers across bridge implementation files.

## Control Flow
The header has no executable flow. It codifies the flow-table group ordering consumed by `bridge.c` and `bridge_mcast.c`; those files create groups at these index ranges and place rules into the matching groups.

## Dependencies
- Includes netdevice, bridge/VLAN/Ethernet headers, rhashtable, xarray, and `fs_core.h`.
- Assumes mlx5 flow table, flow group, flow handle, packet reformat, modify-header, and counter types.

## Integration Points
- Shared by `bridge.c`, `bridge_mcast.c`, `bridge_debugfs.c`, and `bridge_tracepoint.h`.
- Public bridge API in `bridge.h` hides these details from the rest of the driver.
- Tracepoints read private fields directly for logging.

## Risks
- Table index constants are hardware-resource contracts; changing group sizes can alter priority and rule placement.
- State structs contain raw pointers to flow objects; cleanup order must match allocation order in implementation files.
- `mlx5_esw_bridge_port_key()` composes vport and owner VHCA IDs, so key width assumptions matter for xarray uniqueness.

## Test/Build Signals
- Compile-time `static_assert()` failures catch accidental table-size changes.
- Build all bridge files together to validate private API consistency.
- Runtime tests should stress cleanup paths because most resource ownership is represented in these structs.
