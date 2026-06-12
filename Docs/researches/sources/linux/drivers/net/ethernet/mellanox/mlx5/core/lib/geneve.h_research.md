# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/geneve.h

## Purpose
Declares the mlx5 Geneve TLV option management interface and provides no-op fallbacks when eswitch support is disabled.

## Important APIs/Data Structures
The header declares opaque `struct mlx5_geneve` and APIs to create/destroy the manager and add/delete a `struct geneve_opt` TLV option. In non-eswitch builds, create returns NULL, add returns success, and destroy/delete are no-ops.

## Control Flow
Compile-time branching on `CONFIG_MLX5_ESWITCH` selects real declarations or inline stubs.

## Dependencies
Includes `net/geneve.h` for `struct geneve_opt` and `linux/mlx5/driver.h` for mlx5 core types.

## Integration Points
Included by eswitch and tunnel offload code that wants to request Geneve TLV parsing support without depending on implementation details.

## Risks
The non-eswitch add stub returns success, so callers must not assume a hardware TLV object exists in that build. Opaque state means lifecycle misuse is only caught by implementation behavior.

## Test/Build Signals
Compile with and without eswitch support. Runtime tests should focus on `geneve.c` behavior when eswitch is enabled and on caller tolerance for NULL manager in disabled builds.
