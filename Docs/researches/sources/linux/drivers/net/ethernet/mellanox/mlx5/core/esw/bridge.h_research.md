# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge.h

## Purpose
This header exposes the mlx5 E-Switch bridge offload interface to the rest of the driver. It defines the public offloads object and bridge operation prototypes.

## Important APIs/Data Structures
- `struct mlx5_esw_bridge_offloads` stores the eswitch pointer, bridge list, port xarray, debugfs root, notifier/work fields, global ingress flow groups, IGMP/MLD handles, and skip table.
- Public functions cover lifecycle, vport link/unlink, peer link/unlink, FDB create/remove/update/mark, ageing/VLAN/multicast bridge settings, VLAN add/delete, and MDB add/delete.
- Uses `struct net_device`, `switchdev_notifier_fdb_info`, and `netlink_ext_ack` in the public API.

## Control Flow
This file declares but does not implement control flow. The lifecycle starts with `mlx5_esw_bridge_init()`, vports are linked to bridge netdevices, switchdev events create/remove FDB/MDB/VLAN state, and `mlx5_esw_bridge_cleanup()` tears all state down.

## Dependencies
- Includes notifier, list, workqueue, xarray, and `eswitch.h`.
- Forward declares flow table/group and debugfs types.

## Integration Points
- Called by mlx5 eswitch offload/switchdev integration code.
- Implemented primarily by `bridge.c`, `bridge_mcast.c`, and `bridge_debugfs.c`.
- Tracepoints and private structures are defined in `bridge_priv.h`.

## Risks
- `struct mlx5_esw_bridge_offloads` exposes many internal flow handles directly, so implementation files must maintain clear ownership.
- Public callers must hold the expected locks, usually RTNL, though the header does not document every locking requirement.
- Workqueue/notifier members are present in the public object but not initialized in this subset, suggesting integration outside the listed files.

## Test/Build Signals
- Compile users of this header with switchdev bridge offload support.
- API-level tests should verify that netlink extack messages are populated for link/VLAN/MDB failures.
