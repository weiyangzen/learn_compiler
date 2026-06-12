# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec.c

## Purpose

This file implements the mlx5e IPsec XFRM device-offload control plane. It validates XFRM states and policies, converts them to mlx5 acceleration attributes, manages SA and policy lifetimes, handles ESN and lifetime work, registers netdevice offload operations, and initializes or cleans the per-netdevice IPsec context.

## Important APIs/Data Structures

- `mlx5e_ipsec_init`, `mlx5e_ipsec_cleanup`, and `mlx5e_ipsec_build_netdev` attach IPsec capabilities and `xfrmdev_ops` to an mlx5e netdevice.
- `mlx5e_xfrm_add_state`, `mlx5e_xfrm_del_state`, `mlx5e_xfrm_free_state`, `mlx5e_xfrm_advance_esn_state`, and `mlx5e_xfrm_update_stats` implement state callbacks.
- `mlx5e_xfrm_add_policy`, `mlx5e_xfrm_del_policy`, and `mlx5e_xfrm_free_policy` implement packet-offload policy callbacks.
- `mlx5e_ipsec_build_accel_xfrm_attrs` and `mlx5e_ipsec_build_accel_pol_attrs` translate kernel XFRM objects into mlx5 attribute structures.
- Work items handle delayed software limits, ESN object modification, and tunnel MAC refresh on netdevice neighbor updates.

## Control Flow

Initialization checks `mlx5_ipsec_device_caps`, allocates `struct mlx5e_ipsec`, initializes the SA xarray and workqueue, optionally initializes ASO for packet offload, registers neighbor notifications for tunnel mode, and initializes flow steering. Adding an XFRM state validates algorithms, mode, family, ESN, encap, and offload type; allocates an SA entry; builds attributes; creates hardware SA context; installs flow-steering rules; stores the entry in the SADB; and arms any ESN or lifetime work. Deletion removes flow rules and xarray entries, while free releases hardware objects and work state. Policy add performs analogous validation and flow-table installation for packet policies.

## Dependencies

The file depends on kernel XFRM, neighbor notifications, workqueues, xarrays, mlx5 IPsec capability helpers, IPsec flow steering from `ipsec_fs.c`, hardware object helpers from `ipsec_offload.c`, and RX/TX helpers from `ipsec_rxtx.c`. It also interacts with eswitch blocking and netdevice feature bits.

## Integration Points

It is the bridge between Linux `xfrmdev_ops` and mlx5 hardware resources. It integrates with netdevice feature advertisement, flow-steering rule installation, hardware SA object creation, ASO event handling, RX/TX data paths through `offload_handle`, and ethtool/XFRM stats updates.

## Risks

Validation is extensive because unsupported XFRM combinations can otherwise program invalid hardware state. State add has many unwind points across xarray, workqueue, eswitch block, key/object creation, and flow rules. ESN and lifetime events run asynchronously and must synchronize with XFRM locks. Tunnel mode depends on current neighbor MAC data and notification ordering.

## Test/Build Signals

Build requires `CONFIG_MLX5_EN_IPSEC` and XFRM device offload support. Runtime signals include netdevice advertising ESP features, successful state and policy offload, correct rejection messages through extack for unsupported configurations, ESN rollover handling, lifetime expiration callbacks, and clean cleanup with empty SADB and no registered notifiers.
