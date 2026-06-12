# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/sf.h

## Purpose
This header exposes the SF manager API to the rest of mlx5 core and provides no-op stubs when SF manager support is disabled.

## Important APIs/Data Structures
With `CONFIG_MLX5_SF_MANAGER`, it declares hardware-table lifecycle, hardware-table notifier lifecycle, devlink SF table/notifier lifecycle, table-empty query, devlink SF port new/delete, and devlink SF function state get/set. Without the config, it defines stubs for lifecycle and empty-table checks. No structs are defined here.

## Control Flow
Control flow is compile-time gated by `CONFIG_MLX5_SF_MANAGER`. The enabled build routes calls to implementation files; disabled builds return success or empty/no-op behavior.

## Dependencies
It depends on mlx5 core driver types and `lib/sf.h` for SF capability helpers. Enabled prototypes also use devlink and netlink extack types through including contexts.

## Integration Points
Main mlx5 init/cleanup code calls these hooks unconditionally. Devlink operations use the port new/delete and function state callbacks when SF manager support is compiled in.

## Risks
The disabled configuration reports an empty SF table and successful lifecycle calls, so call sites must not assume actual SF support from these stubs. Enabled builds still require firmware capability checks inside implementation code.

## Test/Build Signals
Compile both `CONFIG_MLX5_SF_MANAGER=y` and disabled. Runtime validation occurs through SF manager initialization, devlink SF operations, and cleanup ordering.
