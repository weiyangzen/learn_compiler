# Research: sources/linux/include/uapi/rdma/mlx5_user_ioctl_verbs.h

## Purpose
Defines mlx5 typed values used by the driver-specific uverbs ioctl ABI, including flow table/action types, dmabuf flags, DevX async headers, device-memory types, event-channel flags, packet-pacing allocation flags, UAR allocation type, query-port flags, VAR flags, and register/masked-register payloads.

## Important APIs/Data Structures
- `enum mlx5_ib_uapi_flow_action_flags`, `mlx5_ib_uapi_flow_table_type`, and `mlx5_ib_uapi_flow_action_packet_reformat_type` type mlx5 steering actions.
- `struct mlx5_ib_uapi_devx_async_cmd_hdr` and `mlx5_ib_uapi_devx_async_event_hdr` prefix async DevX completions/events.
- `enum mlx5_ib_uapi_dm_type`, `mlx5_ib_uapi_uar_alloc_type`, `mlx5_ib_uapi_query_port_flags`, and `mlx5_ib_uapi_var_alloc_flags` type ioctl attributes.
- `struct mlx5_ib_uapi_reg` and `mlx5_ib_uapi_query_port` carry register masks and extended vport/query-port data.

## Control Flow
- These values are selected inside attribute payloads whose IDs are defined in `mlx5_user_ioctl_cmds.h`.
- Async DevX command/event users read headers containing the original work request ID or cookie followed by variable output data.
- Query-port requests set a flags bitmap to request optional vport, steering ICM, owner, and register data.

## Dependencies
- Includes `<linux/types.h>` and is included by `mlx5-abi.h`.

## Integration Points
- Used by mlx5 DevX, flow steering, data-direct, packet pacing, UAR, VAR, and device-memory ioctl operations.
- Complements generic RDMA ioctl parsing by giving mlx5-specific attributes a stable typed vocabulary.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Variable-length async `out_data[]` payloads require length validation from the surrounding ioctl or event read.
- Flow table and packet-reformat enum values map to hardware steering domains and must stay stable.

## Test/Build Signals
- Build signal is successful inclusion by mlx5 provider code and `mlx5-abi.h`.
- Runtime signals are correct async DevX event parsing and expected query-port/flow-action behavior for requested flags.

