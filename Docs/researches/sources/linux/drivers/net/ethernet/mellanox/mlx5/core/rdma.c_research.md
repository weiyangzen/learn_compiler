# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/rdma.c

## Purpose
This file enables and disables core RoCE support for mlx5 in eswitch-capable builds. It programs a default RoCE GID and installs RDMA RX steering that allows traffic from the eswitch manager vport.

## Important APIs/Data Structures
External APIs are `mlx5_rdma_enable_roce()` and `mlx5_rdma_disable_roce()`. Internal helpers manage the RDMA RX flow table (`mlx5_rdma_enable_roce_steering()` and disable counterpart), default GID creation, RoCE GID add/delete, and flow rule creation. The persistent state lives in `dev->priv.roce` with flow table, flow group, and allow rule pointers.

## Control Flow
Enable exits early if the device lacks RoCE capability. Otherwise it enables NIC vport RoCE, adds a link-local default GID derived from the device MAC, creates an RDMA RX flow table, creates a source-port flow group, and adds an allow rule for the eswitch manager vport. Each failure unwinds the previously enabled stage. Disable checks whether the flow table exists, tears down steering, deletes the RoCE address, and disables vport RoCE.

## Dependencies
The file depends on vport RoCE commands, RDMA IB GID definitions, IPv6 EUI-48 address construction, mlx5 flow steering APIs, eswitch source-port helpers, and flow table capabilities for RDMA RX.

## Integration Points
It is called by mlx5 core/eswitch lifecycle code when RoCE must be enabled on a device. The header provides stubs when `CONFIG_MLX5_ESWITCH` is disabled.

## Risks
The enable sequence spans vport state, GID table state, and steering objects; unwind order must stay exact. Missing RDMA RX table-miss support returns `-EOPNOTSUPP` after vport/GID setup has started, so callers must rely on the local unwind. Default GID construction assumes `mlx5_query_mac_address()` provides a valid MAC.

## Test/Build Signals
Build with `CONFIG_MLX5_ESWITCH` enabled and disabled. Runtime signals include successful RoCE enable/disable, flow table creation failures, GID programming failures, and traffic acceptance only for expected RDMA RX source-port matches.
