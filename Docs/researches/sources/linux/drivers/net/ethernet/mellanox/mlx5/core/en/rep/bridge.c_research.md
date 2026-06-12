# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/rep/bridge.c

## Purpose
Connects Linux bridge/switchdev events to mlx5 eswitch bridge offloads for representor ports, including bridge membership, VLAN/MDB objects, bridge attributes, and FDB updates.

## Important APIs/Data Structures
`struct mlx5_bridge_switchdev_fdb_work` carries asynchronous FDB add/delete work with copied MAC address, netdev reference, offload context, and add flag. Public lifecycle APIs are `mlx5e_rep_bridge_init()` and `mlx5e_rep_bridge_cleanup()`.

## Control Flow
Init creates eswitch bridge offloads under RTNL, allocates an ordered workqueue, registers switchdev, blocking switchdev, and netdevice notifiers, and starts periodic bridge-update work. Netdevice events validate LAG bridge joining and link/unlink local or peer vports to bridge masters. Blocking switchdev events add/delete VLAN/MDB objects and set bridge attributes. Nonblocking switchdev FDB events either update used status or allocate work for async create/remove under RTNL. Periodic work calls `mlx5_esw_bridge_update()` every second.

## Dependencies
Depends on Linux bridge, switchdev, netevent headers, `esw/bridge.h`, `en_rep.h`, RTNL locking, ordered workqueues, and mlx5 lag/shared-FDB helpers.

## Integration Points
Integrates representor netdevs, LAG masters, and eswitch bridge offloads. It calls into lower eswitch bridge APIs for vport link/unlink, peer link/unlink, VLAN/MDB operations, FDB create/remove/update, and bridge attribute changes.

## Risks
FDB events arrive in atomic/nonblocking contexts, so work allocation uses `GFP_ATOMIC` and defers hardware changes. LAG bridge support requires active shared-FDB lag; validation returns `-EAGAIN` or `-EOPNOTSUPP` otherwise. Notifier registration unwind must match init order.

## Test/Build Signals
Runtime tests should bridge representors and LAG masters, add/delete VLANs/MDBs/FDBs, change ageing/VLAN filtering/protocol/mcast attributes, and verify periodic ageing updates. Build requires `CONFIG_MLX5_BRIDGE`.
