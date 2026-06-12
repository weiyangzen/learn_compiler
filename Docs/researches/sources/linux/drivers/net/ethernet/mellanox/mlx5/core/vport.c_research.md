# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/vport.c

## Purpose
`vport.c` implements mlx5 virtual-port management helpers. It wraps firmware commands for NIC and HCA vport context query/modify operations, including admin state, rate limiting, MAC addresses and lists, VLAN lists, MTU, GUIDs, GIDs, PKEYs, promiscuous mode, local loopback, RoCE state, counters, multiport affiliation, and other-function capabilities.

## Important APIs And Data Structures
- Public helpers include `mlx5_query_vport_state()`, `mlx5_modify_vport_admin_state()`, `mlx5_modify_vport_max_tx_speed()`, `mlx5_query_nic_vport_mac_address()`, `mlx5_modify_nic_vport_mac_address()`, `mlx5_query_nic_vport_mtu()`, `mlx5_modify_nic_vport_mtu()`, `mlx5_modify_nic_vport_mac_list()`, `mlx5_modify_nic_vport_vlans()`, `mlx5_query_hca_vport_gid()`, `mlx5_query_hca_vport_pkey()`, `mlx5_query_hca_vport_context()`, `mlx5_modify_nic_vport_promisc()`, `mlx5_nic_vport_enable_roce()`, and `mlx5_core_query_vport_counter()`.
- Firmware command buffers are declared with `MLX5_ST_SZ_DW()` / `MLX5_ST_SZ_BYTES()` and accessed with `MLX5_SET()`, `MLX5_GET()`, `MLX5_ADDR_OF()`, and byte-copy helpers.
- `mlx5_core_dev`, eswitch vport numbers, function IDs, vhca IDs, and opmod values select whether commands target the owning function, another vport, an SF, or an HCA vport.
- `mlx5_roce_en_lock` serializes RoCE enable/disable transitions around `roce_en` context writes.

## Control Flow
Most helpers allocate small command input/output arrays, fill an opcode plus vport selector fields, invoke `mlx5_cmd_exec_in()`, `mlx5_cmd_exec_inout()`, or a typed command wrapper, then unpack the relevant field from firmware output. NIC-vport helpers generally share `mlx5_query_nic_vport_context()` and then extract or modify one field in the returned context.

List updates build repeated context entries for unicast/multicast MACs or VLANs before issuing `MODIFY_NIC_VPORT_CONTEXT`. HCA vport GID and PKEY queries first query a count when needed, size a flexible output buffer, execute the command, then copy table entries back to callers.

RoCE enable/disable funnels through `mlx5_nic_vport_update_roce_state()`, which updates the NIC vport context under a global mutex. Multiport affiliation first derives a system image GUID and SD group from the master/port devices, then writes affiliate context for the port device; unaffiliation clears the affiliation bit.

## Dependencies
- mlx5 command transport and IFC layout macros from the core driver and `linux/mlx5/*` headers.
- Eswitch and SF helpers for vport numbering, VHCA IDs, and other-function capability access.
- Ethernet helpers for MAC address conversion and validation.
- Firmware support for `QUERY_*_VPORT_CONTEXT`, `MODIFY_*_VPORT_CONTEXT`, `QUERY_VPORT_COUNTER`, and HCA capability commands.

## Integration Points
- mlx5 Ethernet, RDMA, eswitch, SR-IOV, SF, and multiport code call these helpers to synchronize software policy with firmware vport state.
- Netdev configuration paths consume the MAC, MTU, VLAN, promisc, loopback, and speed helpers.
- RDMA/RoCE paths use the GID, PKEY, node GUID, system image GUID, qkey violation, and RoCE-state APIs.
- Capability access helpers bridge eswitch vports to HCA capability commands for other functions.

## Risks
- Command buffer sizing is manual; a mismatch between list counts and `MLX5_ST_SZ_BYTES()` calculations can corrupt command payloads or truncate output.
- Some operations target other vports, so incorrect `other_vport`, vport number, or function-ID selection can modify the wrong function.
- RoCE state changes rely on a global mutex but still depend on firmware state ordering across consumers.
- Endianness-sensitive GUID, MAC, GID, and PKEY copies must match firmware layout exactly.

## Test/Build Signals
- Build coverage requires mlx5 core plus Ethernet/RDMA/eswitch configurations that reference exported vport helpers.
- Runtime signals include firmware command errors returned from each helper and visible netdev/RDMA behavior after MAC, MTU, VLAN, promisc, RoCE, and counter operations.
- Regression tests should exercise PF, VF, SF, and multiport cases, including other-vport access and unsupported-capability fallback paths.
