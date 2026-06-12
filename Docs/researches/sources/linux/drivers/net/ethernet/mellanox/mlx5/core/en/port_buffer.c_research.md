# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/port_buffer.c

## Purpose
Implements manual receive port buffer configuration for mlx5e DCB/PFC. It reads current port buffer state, recalculates lossy/lossless buffers, xoff/xon thresholds, shared-buffer pools, and priority-to-buffer mappings, then writes firmware registers.

## Important APIs/Data Structures
`struct mlx5e_port_buffer` contains per-buffer `mlx5e_bufferx_reg` entries plus total, headroom, spare, and internal sizes. Internal `mlx5e_buffer_pool` and `mlx5_sbcm_params` describe shared buffer pool settings. Public APIs are `mlx5e_port_query_buffer()` and `mlx5e_port_manual_buffer_config()`.

## Control Flow
Query reads PBMC, converts cell counts to bytes, totals network/internal buffer use, and computes spare capacity. Manual config starts from current state, computes xoff from cable length, speed, and MTU, then reacts to requested change bits: cable length updates thresholds, PFC or prio mapping updates lossy flags, buffer size validates total/spare capacity, and prio mapping optionally writes PPTB after PBMC/SBCM/SBPR updates. Shared buffer pool size is split 3:1 between lossy egress and lossless ingress when SBCAM is available.

## Dependencies
Depends on `port_buffer.h`, lower-level port register helpers in `port.c`, DCB/PFC state in `priv->dcbx`, firmware PBMC/SBPR/SBCM/PPTB capabilities, and netdev debug/error logging.

## Integration Points
Used by DCBNL or mlx5e DCB configuration paths to apply PFC, cable length, buffer size, and priority-to-buffer changes. It calls `mlx5e_port_linkspeed()` and PFC/pause query helpers.

## Risks
Buffer math mixes bytes and firmware cells; all writes divide by `port_buff_cell_sz`. Lossless buffers must be large enough for xoff + MTU + cell size, otherwise config fails. Shared-buffer update calls ignore return values from `mlx5e_port_set_sbpr()`, which can hide partial pool update failures.

## Test/Build Signals
Runtime tests should cover PFC toggles, priority remapping, cable length changes, buffer size boundary failures, and devices without SBCAM. Logs include requested and resulting buffer/xoff values.
