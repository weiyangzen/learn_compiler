# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_meter.h

## Purpose
Declares post-meter branching support and packet-color register mapping.

## Important APIs and Data Structures
Defines `packet_color_to_reg` mapping to metadata register C5, opaque `struct mlx5e_post_meter_priv`, and `enum mlx5e_post_meter_type` for rate and MTU meters. Declares table getters, init, and cleanup when class-action support is enabled, with stubs for disabled builds.

## Control Flow
The API lets police parsing create post-meter state for green/red branches, retrieve flow tables for branch targets, and clean it up when a flow is removed.

## Dependencies
Depends on mlx5 register mapping macros, flow table/counter/attr types, and eswitch types supplied by including contexts.

## Integration Points
Included by police and meter code. The packet-color mapping must match ASO meter hardware color output used by `meter.c`.

## Risks
Feature-disabled stubs return `NULL`, so callers must avoid using post-meter tables without checking class-action support. Register mapping changes would affect both matching and ASO color writes.

## Test/Build Signals
Compile-time coverage includes `CONFIG_MLX5_CLS_ACT` enabled and disabled builds. Runtime signals are correct green/red table lookup and police branch behavior.
