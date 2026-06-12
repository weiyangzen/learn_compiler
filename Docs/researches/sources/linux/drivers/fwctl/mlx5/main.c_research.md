# Research: sources/linux/drivers/fwctl/mlx5/main.c

## Purpose
- Implements a fwctl provider for NVIDIA mlx5 ConnectX command-interface access.
- Allocates a firmware user context UID per open file and executes a scoped whitelist of mlx5 firmware commands on that UID.

## Important APIs/Data Structures
- `struct mlx5ctl_uctx` extends `fwctl_uctx` with capability bits and firmware UID.
- `struct mlx5ctl_dev` embeds `fwctl_device` and stores `struct mlx5_core_dev`.
- `mlx5ctl_alloc_uid()` and `mlx5ctl_release_uid()` issue CREATE_UCTX and DESTROY_UCTX firmware commands.
- `mlx5ctl_validate_rpc()` whitelists command opcodes and maps them to fwctl scopes.
- `mlx5ctl_fw_rpc()` validates mailbox sizes, stamps the UID into the input header, calls `mlx5_cmd_do()`, and returns the output mailbox.

## Control Flow
- Auxiliary probe allocates a fwctl device under the mlx5 PCI device, records `mdev`, registers the device, and stores it on the auxiliary device.
- Opening a fwctl file checks firmware capabilities, requests a UID with allowed caps, and saves it in the user context.
- Info ioctl returns the UID and capabilities; close destroys the UID.
- RPC ioctl validates opcode/scope, reuses input storage for output when possible, executes the command, and treats `-EREMOTEIO` as a valid firmware-status response.
- Remove unregisters from fwctl and releases the fwctl object.

## Dependencies
- Depends on mlx5 core device, command mailbox macros, auxiliary bus, fwctl core, and mlx5/fwctl UAPI headers.
- Uses MLX5 command size macros such as `MLX5_ST_SZ_BYTES()` and field accessors `MLX5_GET`/`MLX5_SET`.

## Integration Points
- Binds to auxiliary device name `MLX5_ADEV_NAME ".fwctl"`.
- Reports device type `FWCTL_DEVICE_TYPE_MLX5`.
- Bridges generic fwctl scopes to mlx5 command opcodes and firmware UCTX security labels.

## Risks
- The command whitelist is security-sensitive and also handles resource-leak risk by avoiding object-allocating commands that cannot be cleaned up on FD close.
- UID allocation failure prevents opening the fwctl file; firmware capability changes can alter userspace behavior.
- Reusing `rpc_in` as `rpc_out` is efficient but depends on `mlx5_cmd_do()` copying input before execution.

## Test/Build Signals
- Build success checks mlx5 command definitions and FWCTL namespace imports.
- Runtime signals include fwctl node creation, unique UID reporting, successful query-style opcodes, rejection of non-whitelisted commands, and UID destroy logs on close.
