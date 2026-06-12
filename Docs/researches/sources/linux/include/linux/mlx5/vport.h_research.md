# Research: sources/linux/include/linux/mlx5/vport.h

## Purpose

This header declares mlx5 virtual-port management interfaces. It covers PF/VF/uplink vport identifiers, vport manager detection, administrative state, rate limiting, MAC/MTU/GUID/pkey/GID queries, MAC/VLAN/promiscuous lists, RoCE enablement, local loopback, counters, multiport affiliation, function capability access, and VHCA ID lookup.

## Important APIs/Data Structures

- `MLX5_VPORT_MANAGER(mdev)` checks that the device has vport group manager capability, is Ethernet, and is a PF.
- Vport constants identify PF (`0x0`), first VF (`0x1`), ECPF (`0xfffe`), and uplink (`0xffff`).
- Inline mode enum values describe L2 inline, vport-context inline, and not-required modes.
- State and rate APIs include `mlx5_query_vport_state()`, `mlx5_modify_vport_admin_state()`, `mlx5_query_vport_max_tx_speed()`, and `mlx5_modify_vport_max_tx_speed()`.
- NIC vport APIs cover MAC address, min inline mode, MTU, system image GUID, SD group, node GUID, QKey violation counter, MAC list, promiscuous mode, VLAN list, RoCE enable/disable, local loopback, and down stats.
- HCA vport APIs query GID, P_Key, context, system image GUID, node GUID, counters, and modify HCA vport context.
- Multiport and function APIs affiliate/unaffiliate ports, query system image GUID, query other function capabilities, and query VHCA ID.

## Control Flow

Callers first determine whether they are allowed to manage other vports, commonly via `MLX5_VPORT_MANAGER()`. Query functions fill caller-provided output buffers for the selected vport and port context. Modify functions issue firmware updates for administrative state, rate, MAC, inline, MTU, GUID, promiscuous mode, VLANs, RoCE, local loopback, or HCA context. Multiport affiliation establishes a master/port relationship and must be explicitly undone.

## Dependencies

The file includes `<linux/mlx5/driver.h>` and `<linux/mlx5/device.h>`. It depends on mlx5 capability macros, `mlx5_core_is_pf()`, `struct mlx5_hca_vport_context`, `enum mlx5_list_type`, `union ib_gid`, `ETH_ALEN`, and common kernel integer/bool types.

## Integration Points

This is a central interface for mlx5 SR-IOV, eswitch, representors, NIC configuration, RoCE configuration, and multiport devices. It translates driver policy into firmware vport context operations and exposes per-vport identity and counter state to higher-level networking and RDMA code.

## Risks

Vport identity values are ABI-sensitive and must remain stable. `other_vport`/`vf_num`/`vport` parameters are easy to mix up, especially across PF, VF, ECPF, and uplink contexts. The manager macro only checks a subset of authorization conditions; callers still need correct privilege and device-state handling. Output pointers must be valid and sized for the queried data. Multiport affiliation requires cleanup on device removal.

## Test/Build Signals

Build coverage should verify mlx5 driver/device definitions and IB/network type visibility. Runtime tests should cover PF manager and non-manager paths, vport state/rate changes, MAC/MTU/GUID query and modify operations, MAC/VLAN/promiscuous list handling, RoCE toggling, counter queries, local loopback updates, multiport affiliation cleanup, and VHCA ID/capability queries.
