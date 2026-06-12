# Research: sources/linux/drivers/infiniband/hw/mlx5/ib_virt.c

## Purpose

`ib_virt.c` implements SR-IOV VF management hooks exposed through RDMA device operations. It translates Linux VF link-state and GUID requests into mlx5 HCA vport context commands and reads VF statistics from mlx5 vport counters.

## Important APIs and Data Structures

- `mlx5_ib_get_vf_config()` queries a VF HCA vport context and reports link policy through `struct ifla_vf_info`.
- `mlx5_ib_set_vf_link_state()` modifies the VF port state policy and updates the cached `mdev->priv.sriov.vfs_ctx[vf].policy`.
- `mlx5_ib_get_vf_stats()` queries vport counters and fills `struct ifla_vf_stats`.
- `mlx5_ib_set_vf_guid()` dispatches to `set_vf_node_guid()` or `set_vf_port_guid()` depending on the requested GUID type.
- `mlx5_ib_get_vf_guid()` reads cached node and port GUID validity/value fields from the VF context array.

## Control Flow

The file is mostly direct request handling. Link-state getters and setters translate between Linux `IFLA_VF_LINK_STATE_*` values and mlx5 `enum port_state_policy`. Set operations allocate an HCA vport context, fill `field_select`, call `mlx5_core_modify_hca_vport_context()`, and update the cached VF context only on success.

Statistics allocate a `query_vport_counter_out` buffer, call `mlx5_core_query_vport_counter()` for the requested VF and port, then copy unicast packet/octet and multicast packet counters into netlink-style VF stats. GUID setters follow the same modify-vport pattern with either node or port GUID field selection.

## Dependencies

This file includes `<linux/mlx5/vport.h>` and `mlx5_ib.h`. It depends on the `struct mlx5_ib_dev` wrapper, `to_mdev()`, mlx5 HCA vport query/modify APIs, `mlx5_core_query_vport_counter()`, and the cached `struct mlx5_vf_context` array under `mdev->priv.sriov`.

## Integration Points

`main.c` installs these functions into `mlx5_ib_dev_sriov_ops` when the device is a PF. RDMA/core and netlink-facing code then reach these handlers through the `ib_device_ops` VF management hooks. The cached VF context values updated here are later returned by `mlx5_ib_get_vf_guid()` and used by mlx5 core SR-IOV state.

## Risks

The functions index `vfs_ctx[vf]` directly after relying on callers to supply a valid VF number. Invalid policy values return `-EINVAL`; callers need to surface that clearly. The stats path maps only a subset of mlx5 counters into `ifla_vf_stats`, so unsupported or absent counters remain invisible. Cache consistency depends on only updating `vfs_ctx` after successful firmware modification.

## Test and Build Signals

Build signals are the PF-only operation table in `main.c` and successful compilation with vport structures. Runtime tests should cover getting and setting each supported VF link state, rejecting invalid states, setting and reading node and port GUIDs, and verifying VF packet/byte counters change after traffic. Error-injection tests should confirm allocations and firmware command failures return without corrupting cached VF state.
