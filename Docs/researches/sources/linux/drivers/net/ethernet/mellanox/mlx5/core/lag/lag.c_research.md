# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lag/lag.c

## Purpose
`lag.c` implements mlx5 multi-port LAG coordination. It tracks PF devices and netdevices, reacts to Linux bonding events, activates/modifies/deactivates firmware LAG, manages RoCE/SR-IOV/shared-FDB/MPESW interactions, maintains LAG demux flow tables, exposes peer/query helpers, and coordinates state across HCA ports through devcom.

## Important APIs/Data Structures
The central object is `struct mlx5_lag` from `lag.h`, containing mode, flags, registered PF xarray, tracker state, workqueue, bond work, devcom notifier, MP/MPESW/port-selection state, demux flow table/group, and demux-rule xarray. Per-port state lives in `struct lag_func`; bond state lives in `struct lag_tracker`.

Public/exported APIs include LAG command wrappers (`mlx5_cmd_create_vport_lag()`, `mlx5_cmd_destroy_vport_lag()`), activation/control (`mlx5_activate_lag()`, `mlx5_deactivate_lag()`, `mlx5_modify_lag()`, `mlx5_disable_lag()`, `mlx5_lag_disable_change()`, `mlx5_lag_enable_change()`), registration (`mlx5_lag_add_mdev()`, `mlx5_lag_remove_mdev()`, `mlx5_lag_add_netdev()`, `mlx5_lag_remove_netdev()`), demux APIs (`mlx5_lag_demux_init()`, `mlx5_lag_demux_cleanup()`, `mlx5_lag_demux_rule_add()`, `mlx5_lag_demux_rule_del()`), and query helpers (`mlx5_lag_is_roce()`, `mlx5_lag_is_active()`, `mlx5_lag_is_master()`, `mlx5_lag_is_sriov()`, `mlx5_lag_is_shared_fdb()`, `mlx5_lag_mode_is_hash()`, `mlx5_lag_get_slave_port()`, `mlx5_lag_get_num_ports()`, `mlx5_lag_get_next_peer_mdev()`, `mlx5_lag_query_bond_speed()`, `mlx5_lag_query_cong_counters()`).

## Control Flow
Device registration first checks LAG capability, registers an HCA devcom component keyed by system image GUID/network namespace, creates or joins a shared `mlx5_lag`, adds the PF to the xarray, registers a port-change notifier, sends a devcom pair event, and creates debugfs. Devcom pair events mark the master as the PF with the lowest mlx5 device index once all LAG ports are present.

Netdevice events update a copied `lag_tracker`: `CHANGEUPPER` determines whether exactly the mlx5 ports are enslaved to a supported bond mode, `CHANGELOWERSTATE` records per-port link/tx state, and `CHANGEINFODATA` refreshes inactive-slave state. Changes update bond speed and queue delayed bond work. Bond work takes the devcom component lock, serializes on `ldev->lock`, skips while mode changes are in progress, and calls `mlx5_do_bond()`.

`mlx5_do_bond()` activates LAG when bonded and inactive, modifies mapping when bonded and active, or disables LAG when unbonded. Activation computes mode flags, builds virtual-to-physical mapping, optionally creates hash-based port selection, sends `CREATE_LAG`, optionally creates shared single-FDB wiring, manages auxiliary device rescans/RoCE state, notifies active-backup lower-state listeners, and updates aggregated vport speed. Modification recomputes mapping and sends either port-selection updates plus active-port updates or `MODIFY_LAG`. Deactivation tears down shared FDB, destroys firmware LAG, destroys hash port selection, resets buckets, and removes drop rules.

Demux init creates either a software flow table/group for scalable device mode or a firmware LAG demux table. Rule add/delete stores per-vport flow handles in an xarray and destroys all remaining rules on cleanup.

## Dependencies
The file depends on Linux netdevice/bonding notifiers, mlx5 firmware LAG commands, devcom, e-switch offloads and ACL helpers, flow steering APIs, RoCE state helpers, port selection support, multipath/MPESW modules, mlx5 auxiliary device rescans, and PCI/device core state.

## Integration Points
Core device probe/remove calls mdev registration. Ethernet netdevice attach/detach calls netdev registration. Bonding changes drive firmware LAG state. E-switch code uses shared-FDB and demux helpers. Other mlx5 subsystems query active LAG mode, master status, peer devices, slave port mapping, bond speed, and congestion counters.

## Risks
This file has multiple synchronization domains: global `lag_lock` for short snapshots, `ldev->lock` for state changes, devcom component locking for cross-device serialization, workqueue serialization, and xarray state. Mode transitions are disruptive because they rescan drivers, disable/enable IB auxiliary devices, manipulate RoCE, and change e-switch FDB topology. Shared-FDB activation has complex rollback requirements. Demux rule storage must stay balanced with flow-rule creation/destruction.

## Test/Build Signals
Runtime signals include bond enslave/release behavior, active-backup link failover, hash mapping updates, debugfs state, devlink/e-switch shared-FDB behavior, demux rule creation warnings, vport aggregate speed changes, and LAG command failures requiring driver restart. Build signals include dependencies on `CONFIG_MLX5_ESWITCH`, bonding notifier structures, MP/MPESW helpers, and flow steering APIs.
