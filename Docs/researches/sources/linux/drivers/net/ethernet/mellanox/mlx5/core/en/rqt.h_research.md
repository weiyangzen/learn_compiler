# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/rqt.h

## Purpose
Declares the receive queue table abstraction used by mlx5e RX steering and RSS code.

## Important APIs and Data Structures
Defines `MLX5E_INDIR_MIN_RQT_SIZE`, `struct mlx5e_rss_params_indir`, and `struct mlx5e_rqt`. The public API covers uniform indirection setup, direct and indirect RQT initialization, destruction, RQTN access, RQT sizing, XOR8 channel limits, and direct/indirect redirection.

## Control Flow
The header does not implement control flow beyond inline `mlx5e_rqt_get_rqtn`. It defines the contract: callers allocate a `struct mlx5e_rqt`, initialize it against a core device and initial RQ list, then redirect or destroy it through the exported functions.

## Dependencies
Includes `linux/kernel.h` and forward-declares `struct mlx5_core_dev`. It depends on mlx5e consumers including RSS and RX resource code to provide RQNs, vHCA IDs, hash function selection, and indirection tables.

## Integration Points
Included by `rss.h`, `rx_res.h`, and implementation files that need hardware RQ table numbers for TIR builders. Its structures are embedded inside RSS contexts and direct-channel RX resources.

## Risks
The `struct mlx5e_rqt` stores the primary device pointer, RQTN, and configured size; callers must not redirect before successful initialization or use after destroy. Indirection table sizes must remain synchronized with RSS channel-count updates.

## Test/Build Signals
Compile-time users should resolve all prototypes and the inline getter. Runtime confidence comes from RSS creation, channel activation, ethtool RSS table changes, and direct RQT redirects succeeding without mlx5 command errors.
