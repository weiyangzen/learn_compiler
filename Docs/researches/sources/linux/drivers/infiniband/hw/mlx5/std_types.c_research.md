# Research: sources/linux/drivers/infiniband/hw/mlx5/std_types.c

## Purpose
`std_types.c` extends standard RDMA uverbs objects for mlx5-specific operations. It adds ioctl methods to query a PD number, query mlx5 port/eswitch metadata, and retrieve a data-direct sysfs path.

## Important APIs/Data Structures
- Uverbs handlers: `MLX5_IB_METHOD_PD_QUERY`, `MLX5_IB_METHOD_QUERY_PORT`, and `MLX5_IB_METHOD_GET_DATA_DIRECT_SYSFS_PATH`.
- Helper fillers: `fill_vport_icm_addr`, `fill_vport_vhca_id`, `fill_multiport_info`, and `fill_switchdev_info`.
- UAPI definitions are declared with `DECLARE_UVERBS_NAMED_METHOD`, `ADD_UVERBS_METHODS`, and `mlx5_ib_std_types_defs`.
- Uses response structures such as `struct mlx5_ib_uapi_query_port` and mlx5 user ioctl attribute IDs.

## Control Flow
- PD query obtains the PD object from the uverbs attribute bundle, converts it to `mlx5_ib_pd`, and copies out the PDN.
- Query port copies in a port number, gets the user context and mlx5 device, validates the port, then fills switchdev metadata when eswitch offloads are active or multiport VHCA data when multiport is enabled. The response is copied with zero-fill semantics for absent optional fields.
- Switchdev info gets the representor and core eswitch device, returns vport number, vport VHCA ID for non-uplink vports, owner VHCA ID, optional steering ICM addresses, and optional reg_c0 match metadata.
- Data-direct sysfs path lookup locks `data_direct_lock`, verifies a data-direct device exists, obtains the kobject path, checks caller output capacity, copies the path, then unlocks and frees temporary memory.
- The final `mlx5_ib_std_types_defs` chains the new method trees into the standard PD and device object definitions.

## Dependencies
- Uses RDMA uverbs ioctl/named-ioctl macros, mlx5 user ioctl command headers, mlx5 core/eswitch/vport APIs, local `mlx5_ib.h`, and `data_direct.h`.
- Depends on ucontext conversion through `ib_uverbs_get_ucontext` and `to_mucontext`.

## Integration Points
- User-space mlx5 providers can issue these methods on standard PD/device objects to discover PDN, switchdev port metadata, steering ICM addresses, VHCA IDs, and data-direct sysfs location.
- Eswitch representor state and data-direct device lifetime are external to this file but surfaced here through uverbs.

## Risks
- Port metadata is mode-dependent; switchdev and multiport paths fill different fields, and unsupported modes intentionally return mostly zeroed responses.
- Data-direct path retrieval is sensitive to locking and output buffer length; wrong length handling can expose truncated paths or return incorrect errors.
- Exposing steering ICM addresses and vport metadata requires correct capability checks (`sw_owner`, `sw_owner_v2`, metadata enabled).
- Uverbs struct declarations must preserve ABI size/field compatibility.

## Test/Build Signals
- Build signals include valid uverbs macro expansion and matching mlx5 user ioctl attribute IDs.
- Runtime tests should issue PD query, query-port in normal/multiport/switchdev representor modes, verify optional flags match populated fields, and test data-direct path success, `-ENODEV`, and `-ENOSPC` cases.
