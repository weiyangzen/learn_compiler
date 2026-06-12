# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/eswitch.c

## Purpose

`eswitch.c` implements the core mlx5 embedded switch lifecycle, legacy SR-IOV forwarding behavior, vport state management, vport event handling, and common devlink-facing vport administration. It is the main non-offload eswitch control file: it allocates the eswitch object and vport array, enables or disables the eswitch in legacy or offloads mode, synchronizes vport address/promiscuity state to hardware, and exposes helpers for MAC, VLAN, state, statistics, VHCA id, and mode-locking.

The file delegates mode-specific work to legacy and offload helpers. Legacy L2 forwarding and ACL setup are driven here, while switchdev-specific steering is entered through `esw_offloads_enable()` and related APIs implemented in `eswitch_offloads.c`.

## Important APIs/Data Structures

- `struct vport_addr` tracks per-vport unicast/multicast MAC entries, pending add/delete action, owning vport, installed flow rule, MPFS state, and whether the address was added for all-multicast promiscuity.
- `mlx5_eswitch_init()` and `mlx5_eswitch_cleanup()` allocate/free `struct mlx5_eswitch`, register devlink params, create the workqueue, initialize vports, initialize offloads and QoS, and set default mode and encap state.
- `mlx5_eswitch_enable_locked()`, `mlx5_eswitch_enable()`, `mlx5_eswitch_disable_locked()`, `mlx5_eswitch_disable()`, and `mlx5_eswitch_disable_sriov()` manage FDB creation, ACL namespace setup, event notifiers, QoS init, and mode-specific enable/disable.
- `mlx5_esw_vport_enable()` and `mlx5_esw_vport_disable()` set up ACLs, query capabilities, arm/disarm events, map VHCA ids, run the vport change handler, and update active-vport counts.
- Vport admin APIs include `mlx5_eswitch_set_vport_mac()`, `mlx5_eswitch_set_vport_state()`, `__mlx5_eswitch_set_vport_vlan()`, `mlx5_eswitch_get_vport_config()`, and `mlx5_eswitch_get_vport_stats()`.
- Locking helpers include `mlx5_esw_hold()`, `mlx5_esw_release()`, `mlx5_esw_get()`, `mlx5_esw_put()`, `mlx5_esw_try_lock()`, `mlx5_esw_lock()`, and `mlx5_esw_unlock()`.

## Control Flow

Initialization starts in `mlx5_eswitch_init()`. It first checks whether the device is a vport/eswitch manager, allocates the eswitch, registers the `esw_multiport` devlink param, creates debugfs and a single-thread workqueue, queries host-function state for ECPF managers, allocates all supported vports in an xarray, initializes offload representor bookkeeping, initializes QoS, sets up locks and metadata allocators, and chooses the default encap mode based on firmware capabilities.

Enable flow starts in `mlx5_eswitch_enable()`, which disables LAG changes around first-time FDB creation. `mlx5_eswitch_enable_locked()` validates FDB support, reads devlink parameters, creates ingress/egress ACL namespaces, updates VF counts, registers the NIC vport change notifier, initializes QoS, and then calls either `esw_legacy_enable()` or `esw_offloads_enable()` depending on `esw->mode`. It marks the FDB as created and notifies eswitch users of the mode.

Vport enable calls `esw_vport_setup()`, which creates legacy or offload ACLs, queries per-function capabilities, applies admin state and VLAN insertion/strip settings, and records MAC/GUID. The vport is marked enabled, trusted defaults are applied for manager ports, VHCA id mapping is installed when supported, and `esw_vport_change_handle_locked()` synchronizes MAC lists and receive mode into hardware rules.

Vport event handling flows from the EQ notifier `eswitch_vport_event()` to queued work on `esw->work_queue`. `esw_vport_change_handler()` takes `state_lock` and calls `esw_vport_change_handle_locked()`, which queries UC/MC address lists and promiscuity settings, applies pending add/delete actions to MPFS and FDB rules, updates all-multicast replication, and rearms events if the vport is still enabled.

Disable flow unregisters notifiers, notifies users, disables mode-specific resources, destroys ACL namespaces, unloads vports/representors, and resets mode to legacy for full disable.

## Dependencies

This file depends on mlx5 command interfaces, vport commands, flow steering, MPFS, EQ notifier support, devlink, debugfs, LAG controls, ECPF helpers, legacy/offload ACL helpers, QoS, and IPsec helper state. It also relies on `eswitch.h` for the main eswitch/vport structures and iterator macros.

Key external helpers include `mlx5_modify_nic_vport_*`, `mlx5_query_nic_vport_*`, `mlx5_cmd_exec*`, `mlx5_eq_notifier_register()`, `mlx5_mpfs_add_mac()`, `mlx5_add_flow_rules()`, `esw_legacy_enable()`, `esw_offloads_enable()`, `esw_acl_*_lgcy_setup()`, and `mlx5_esw_qos_*()`.

## Integration Points

The file is the common integration point for SR-IOV, ECPF, SF, adjacent vports, representor load/unload, devlink mode changes, and hardware vport contexts. It calls into `eswitch_offloads.c` when in switchdev/offloads mode, while offloads code calls back into this file for vport lifecycle and host PF HCA state.

It also exports mode and encap queries used by other mlx5 modules, registers notifier chains for eswitch mode changes, and maintains the `vhca_map` used by offload metadata/VHCA lookup paths.

## Risks

- Vport state is highly concurrent: EQ events, devlink operations, SR-IOV enable/disable, and mode changes must coordinate through `state_lock`, `mode_lock`, devlink locking, and workqueue generation checks.
- Legacy MAC-list synchronization uses pending action markers in hash tables; missing a cleanup path can leave MPFS entries or flow rules installed.
- The same enable/disable API handles PF, VF, ECPF, EC VF, SF, and adjacent vports, increasing rollback complexity.
- QoS and IPsec state must be released in the correct order during vport disable or SR-IOV teardown.
- Some failure paths intentionally continue after hardware command errors by warning only, so behavior can be partially applied on failing firmware commands.

## Test/Build Signals

Build coverage should include `CONFIG_MLX5_ESWITCH`, SR-IOV, ECPF where available, and offloads support. Runtime signals include successful eswitch init/cleanup, legacy SR-IOV enable/disable, switchdev enable/disable through devlink, VF count changes, vport MAC/VLAN/link-state changes, vport stats queries, and host PF enable/disable on ECPF devices. Fault paths worth testing include unsupported FDB capabilities, ACL namespace creation failure, vport capability query failure, representor load failure, and event delivery during vport disable.
