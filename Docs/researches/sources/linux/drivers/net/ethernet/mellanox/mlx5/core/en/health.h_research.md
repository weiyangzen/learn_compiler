# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/health.h

## Purpose
Declares mlx5e health reporter, recovery, diagnostic formatting, and resource dump helpers.

## Important APIs/Data Structures
- `cqe_syndrome_needs_recover()` identifies CQE syndromes that require recovery.
- `struct mlx5e_err_ctx` bundles reporter context and recovery callback.
- Declares TX/RX reporter hooks, CQ/EQ fmsg helpers, channel recovery functions, and resource dump helpers.
- `MLX5E_REPORTER_PER_Q_MAX_LEN` sizes per-queue reporter labels.

## Control Flow
The inline syndrome helper returns true for local length, local QP operation, and wrapper CQE errors. Other functions are implemented in health and reporter modules and invoked from error paths.

## Dependencies
Depends on `en.h` for mlx5e queue/private structures and `diag/rsc_dump.h` for resource dump keys.

## Integration Points
Included by mlx5e TX/RX reporter implementations, channel recovery paths, and queue error handlers.

## Risks
Syndrome classification affects whether recovery is attempted. The error context callback must remain valid for the reporter path and direct fallback path.

## Test/Build Signals
Compile catches reporter and recovery prototype drift. Runtime signals include expected recovery on classified CQE syndromes and devlink health reports with CQ/EQ/resource details.
