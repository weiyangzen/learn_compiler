# Research: sources/linux/drivers/infiniband/hw/mlx5/ib_rep.c

## Purpose

`ib_rep.c` implements RDMA representor support for mlx5 eswitch switchdev mode. It registers an auxiliary representor driver, loads and unloads per-vport RDMA representor ports, creates raw Ethernet RDMA devices for uplink representors, binds representor ports to netdevices, and installs send-to-vport steering rules for raw packet send queues.

## Important APIs and Data Structures

- `mlx5r_rep_init()` and `mlx5r_rep_cleanup()` register and unregister the `mlx5r_rep_driver` auxiliary driver.
- `rep_ops` supplies eswitch representor callbacks: `load`, `unload`, and `get_proto_dev`.
- `mlx5_ib_vport_rep_load()` creates or attaches RDMA representor state for a vport.
- `mlx5_ib_vport_rep_unload()` detaches netdevices, clears representor private data, removes demux rules, and tears down uplink-created RDMA devices.
- `create_flow_rule_vport_sq()` adds a send-to-vport rule for a representor SQ.
- `mlx5_ib_get_rep_netdev()` maps an eswitch vport to its Ethernet representor netdevice.

## Control Flow

Module initialization in `main.c` calls `mlx5r_rep_init()`, which registers the auxiliary driver for `.rdma-rep`. Probe registers `rep_ops` with the mlx5 eswitch. When the eswitch loads a representor, `mlx5_ib_vport_rep_load()` determines the representor's RDMA port index, including shared-FDB and multiport-eswitch adjustments. Uplink representors create a new `mlx5_ib_dev` using `raw_eth_profile`; non-uplink vports attach to the existing uplink representor device by setting `dev->port[vport_index].rep` and binding the port netdevice.

For shared FDB LAG, the load path may take ownership of RDMA transport flow-table roots from peers before registering the uplink RDMA device, then registers peer vport reps after the master is up. Unload reverses the mapping, removes LAG demux rules, clears `rep_data[REP_IB].priv`, and, for uplink representors, unregisters peer reps, releases RDMA transport ownership, and calls `__mlx5_ib_remove()`.

## Dependencies

The file includes `ib_rep.h` and `srq.h`, and relies on `mlx5_ib.h` for `struct mlx5_ib_dev`, `raw_eth_profile`, and `__mlx5_ib_add()` / `__mlx5_ib_remove()`. It uses mlx5 eswitch, LAG, flow-steering, and vport APIs such as `mlx5_eswitch_register_vport_reps()`, `mlx5_eswitch_get_proto_dev()`, `mlx5_lag_for_each_peer_mdev()`, `mlx5_lag_demux_rule_add()`, and `mlx5_fs_set_root_dev()`.

## Integration Points

`main.c` registers this representor driver during module init and unregisters it during cleanup. The representor path uses `raw_eth_profile` from `main.c` so representor devices get raw packet oriented port operations. `create_flow_rule_vport_sq()` is declared in `ib_rep.h` and is used by raw packet SQ setup elsewhere in the mlx5 RDMA driver to direct packets to the represented vport.

## Risks

Shared-FDB and MPESW index calculations are subtle; an off-by-one port index can bind the wrong netdevice or demux rule. Transport ownership migration must roll back both TX and RX roots if one update fails. Unload has multiple early returns for non-master shared-FDB uplinks, so stale `rep_data` or demux state should be considered in failure testing. `create_flow_rule_vport_sq()` returns `NULL` for non-representor or zero-port cases and `ERR_PTR(-EINVAL)` for missing port reps; callers must distinguish those cases.

## Test and Build Signals

Build signals include successful compilation under `CONFIG_MLX5_ESWITCH` and correct no-op fallbacks from `ib_rep.h` when eswitch support is disabled. Runtime signals include auxiliary `.rdma-rep` probe/remove, eswitch vport representor registration, uplink raw Ethernet RDMA device creation, peer vport registration in shared-FDB LAG, correct `ib_device_set_netdev()` binding per RDMA port, and clean teardown without lingering demux rules or transport root ownership.
