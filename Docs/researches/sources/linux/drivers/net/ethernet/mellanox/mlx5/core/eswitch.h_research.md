# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/eswitch.h

## Purpose

`eswitch.h` is the central internal interface for the mlx5 eswitch subsystem. It defines the main eswitch, vport, FDB, offload, flow-attribute, devlink-port, and iterator types used by the core eswitch, legacy SR-IOV, switchdev offloads, ACL, QoS, representor, and devlink code.

The header also declares the public internal APIs for eswitch lifecycle, vport lifecycle, flow-rule programming, devlink eswitch controls, representor management, metadata, VHCA mapping, peer offloads, IPsec blocking, and mode locking. When `CONFIG_MLX5_ESWITCH` is disabled, it supplies a limited set of stubs.

## Important APIs/Data Structures

- `struct mlx5_vport` represents a PF/VF/SF/uplink/ECPF vport. It stores UC/MC address lists, promisc/allmulti rules, ingress and egress ACL state, metadata, VHCA id, adjacent-vport information, admin info, QoS scheduling nodes, enable state, devlink port, and aggregate max TX speed.
- `struct mlx5_eswitch` owns the eswitch device pointer, notifier, FDB table, legacy multicast table, debugfs/workqueue state, vport xarray, locks, user count, QoS domain state, bridge/offload state, mode, manager/host vport ids, function-change state, devlink parameters, peer pairing, devcom component, and IPsec VF count.
- `struct mlx5_eswitch_fdb` has legacy and offloads variants. Legacy stores the main FDB and VEPA state. Offloads stores FDB namespace, slow/TC/drop tables, miss groups/rules, peer miss state, per-vport table cache, chain state, and indirect-table state.
- `struct mlx5_esw_offload` stores switchdev/offload resources: restore/offloads tables, mapping pool, IPsec TX policy table, representor xarray, peer flow state, encap/decap tables, mod-header table, termination table, VHCA map, representor ops, inline/encap mode, flow count, blockers, metadata IDA, and host number.
- `struct mlx5_esw_flow_attr` is the eswitch-specific flow attribute payload used by TC/offload code, including input representor, destination vports, VLAN push data, tunnel/decap/reformat objects, internal port data, and term-table handles.
- `struct esw_vport_tbl_namespace` and `struct mlx5_vport_tbl_attr` describe per-vport FDB table namespace and lookup attributes.

Important function groups include eswitch lifecycle (`mlx5_eswitch_init()`, `mlx5_eswitch_enable()`, `mlx5_eswitch_disable()`), vport lifecycle (`mlx5_esw_vport_alloc()`, `mlx5_esw_vport_enable()`), flow programming (`mlx5_eswitch_add_offloaded_rule()`, `mlx5_eswitch_add_fwd_rule()`), devlink controls, representor management, metadata helpers, and concurrency helpers.

## Control Flow

The header itself has no runtime execution beyond inline helpers, but it establishes the subsystem topology:

1. Device initialization calls eswitch lifecycle APIs and fills `struct mlx5_eswitch`.
2. Vport allocation populates `esw->vports`, marked by xarray marks for host functions, VFs, and SFs.
3. Mode enable creates either legacy or offload FDB resources in `esw->fdb_table`.
4. Vport enable attaches ACLs, QoS state, metadata, and representors based on mode.
5. TC and representor code use `struct mlx5_esw_flow_attr` plus flow-rule APIs to install FDB rules.
6. Devlink operations call mode, inline, encap, function, and port controls declared here.

Inline helpers encode important policy, including eswitch manager checks, manager-vport ownership, first-host-vport selection, devlink port index encoding, VLAN capability checks, FDB-created checks, and vport iteration by xarray marks.

## Dependencies

The header includes Linux networking and xarray headers, devlink, mlx5 device/eswitch/vport/flow-steering APIs, MPFS, flow-chain helpers, SF support, TC connection tracking, and TC sample support. Many declarations depend on `CONFIG_MLX5_ESWITCH`; IPsec function declarations are gated by `CONFIG_XFRM_OFFLOAD`.

The structures integrate with firmware capability macros such as `MLX5_CAP_GEN`, `MLX5_CAP_ESW`, and `MLX5_CAP_ESW_FLOWTABLE`, plus kernel primitives including mutexes, rwsems, atomics, refcounts, workqueues, xarrays, hashtables, notifiers, and debugfs.

## Integration Points

This header is the contract between `eswitch.c`, `eswitch_offloads.c`, QoS, ACL implementations, devlink port code, representor drivers, TC offload code, LAG/devcom peer handling, IPsec offloads, and SF management. Its exported symbols are used outside the eswitch implementation to query mode, get core devices, register representors, obtain protocol devices, add send-to-vport rules, create LAG demux rules, and block mode/encap/IPsec changes.

The fallback stubs allow other driver units to compile without eswitch support while returning neutral values or `-EOPNOTSUPP` where needed.

## Risks

- This header exposes many internal fields directly, so invariants are distributed across multiple files rather than enforced by accessor-only APIs.
- Several structures contain unions for legacy/offloads state; users must only access the active mode's side.
- Xarray marks are scarce, leading to special EC VF range iteration that assumes EC SR-IOV is enabled.
- Metadata, VHCA id, and source-port matching behavior depends on firmware capabilities and mode flags, so callers must use the helper APIs consistently.
- Stub behavior under `!CONFIG_MLX5_ESWITCH` can hide missing feature coverage if callers do not check return values carefully.

## Test/Build Signals

Build signals include successful compilation with eswitch enabled and disabled, with and without `CONFIG_XFRM_OFFLOAD`, and with TC action/offload support. Runtime validation should cover vport iteration for PF/VF/SF/ECVF/uplink, mode transitions, representor registration/unregistration, metadata enable/disable, flow-rule add/delete, devlink port function operations, and peer offload pairing. Static analysis should pay attention to mode-specific union access and lock coverage around `state_lock`, `mode_lock`, QoS domain state, and offload table caches.
