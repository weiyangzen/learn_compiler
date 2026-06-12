# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act_stats.h

## Purpose
Declares the mlx5e TC action statistics handle API.

## Important APIs and Data Structures
Forward-declares `struct mlx5e_tc_act_stats_handle` and declares `mlx5e_tc_act_stats_create` and `mlx5e_tc_act_stats_free`.

## Control Flow
The header exposes a simple lifecycle: allocate a stats manager before using per-action counters and free it during TC teardown.

## Dependencies
Includes Linux flow offload definitions and `en/tc_priv.h`, matching the implementation's TC offload context.

## Integration Points
Included by TC offload setup/teardown code that owns per-action stats infrastructure.

## Risks
The handle is opaque; callers must pair create/free and avoid using action stats after teardown.

## Test/Build Signals
Compile-time signal is prototype consistency. Runtime signal is successful TC action stats manager initialization and cleanup.
