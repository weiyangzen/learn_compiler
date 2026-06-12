# Research: sources/linux/include/uapi/fwctl/mlx5.h

## Purpose
`mlx5.h` defines MLX5-specific fwctl discovery data. It documents that MLX5 firmware commands are sent through fwctl using a firmware User Context ID and a capability set aligned with fwctl security scopes.

## Important APIs/Data Structures
`struct fwctl_info_mlx5` is returned as `FWCTL_INFO` `out_device_data`. It contains `uid`, the firmware user-context identifier forced into command headers, and `uctx_caps`, the capabilities enabled for that context.

## Control Flow
Userspace opens the fwctl device, confirms `FWCTL_DEVICE_TYPE_MLX5`, reads the MLX5 info payload, and then builds firmware commands in the MLX5 command format. Each command submitted through `FWCTL_RPC` is associated with the bound user context.

## Dependencies
The header includes `linux/types.h`. It references MLX5 firmware command layouts conceptually but does not include the internal `mlx5_ifc.h` command definitions.

## Integration Points
The ABI sits between the generic fwctl device and MLX5 firmware management/debug tools. The kernel driver binds each fd to a firmware user context and mediates scopes.

## Risks
Userspace must use command layouts compatible with the device firmware and driver policy. Incorrect capability interpretation can produce unsupported commands, and debug-write scopes can affect device support state.

## Test/Build Signals
Signals include successful inclusion by fwctl tools, `FWCTL_INFO` size handling, correct `uid` propagation in accepted commands, permission tests for scopes, and negative tests for commands outside `uctx_caps`.
