# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/dim.h

## Purpose
Defines mlx5e Dynamic Interrupt Moderation conversion helpers and declares RX/TX DIM worker/change APIs.

## Important APIs/Data Structures
- `mlx5e_dim_cq_period_mode()` converts a boolean CQE-start flag to DIM CQ period mode.
- `mlx5e_cq_period_mode()` converts DIM period mode to mlx5 CQ period mode.
- Declares `mlx5e_rx_dim_work()`, `mlx5e_tx_dim_work()`, `mlx5e_dim_rx_change()`, and `mlx5e_dim_tx_change()`.

## Control Flow
Inline conversion switches over DIM enum values and warns once on unsupported values before falling back to EQE-start mode.

## Dependencies
Depends on Linux DIM APIs, mlx5 IFC CQ period mode enums, and forward-declared mlx5e queue structures.

## Integration Points
Used by channel and queue configuration code to translate user/kernel DIM settings into mlx5 hardware CQ moderation modes.

## Risks
Fallback on unknown DIM modes avoids crashes but may mask configuration drift. Worker prototypes must match implementations in DIM-specific mlx5e code.

## Test/Build Signals
Compile with DIM and mlx5e. Runtime signals include correct CQ moderation behavior when DIM is enabled, disabled, or toggled.
