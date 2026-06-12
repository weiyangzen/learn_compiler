# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/fs_ethtool.h

## Purpose
Declares ethtool RX flow steering APIs for mlx5e and supplies disabled-build stubs.

## Important APIs/Data Structures
- Forward-declares `struct mlx5e_priv` and `struct mlx5e_ethtool_steering`.
- APIs allocate/free ethtool steering state, initialize/cleanup steering, set/get RX hash fields, and set/get RXNFC rules.
- Stubs return `-EOPNOTSUPP` where RXNFC support is disabled.

## Control Flow
No standalone flow. Enabled builds call into ethtool steering implementation; disabled builds compile callers against no-op or unsupported-return helpers.

## Dependencies
Depends on ethtool RXNFC types and `struct mlx5e_flow_steering` from include context.

## Integration Points
Included by mlx5e flow steering and ethtool operations that expose user-configurable receive classification.

## Risks
Callers must tolerate `-EOPNOTSUPP` in disabled builds. API signatures must stay aligned with ethtool command structures.

## Test/Build Signals
Compile both `CONFIG_MLX5_EN_RXNFC` enabled and disabled. Runtime signals are ethtool RXNFC rule/hash operations on enabled builds and clean unsupported errors otherwise.
