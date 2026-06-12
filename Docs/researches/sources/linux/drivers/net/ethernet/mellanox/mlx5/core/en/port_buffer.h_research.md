# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/port_buffer.h

## Purpose
Defines mlx5e port-buffer constants, capability checks, data structures, and public DCB buffer configuration APIs.

## Important APIs/Data Structures
Defines eight network buffers, ten total buffers, default cable length, `MLX5_BUFFER_SUPPORTED()`, change-bit flags, `struct mlx5e_bufferx_reg`, and `struct mlx5e_port_buffer`. Declares `mlx5e_port_manual_buffer_config()` and `mlx5e_port_query_buffer()`.

## Control Flow
Callers query current buffer state into `mlx5e_port_buffer`, then invoke manual config with a change mask plus optional MTU, PFC, buffer-size, and prio-to-buffer inputs. The implementation applies only requested changes and updates cached xoff.

## Dependencies
Includes `en.h` and `port.h`, so it depends on mlx5e private state, DCB fields, and lower-level port register helpers.

## Integration Points
Used by mlx5e DCB/PFC configuration code and relies on port register helpers for PBMC, PPTB, SBPR, and SBCM.

## Risks
The capability macro checks only PBMC/PPTB PCAM availability and PCAM itself; shared-buffer class management is separately optional in implementation. Callers must pass arrays sized for eight priorities/buffers.

## Test/Build Signals
Build validates DCB and port helper declarations. Runtime validation includes querying buffers and applying every change-bit combination on supported and unsupported hardware.
