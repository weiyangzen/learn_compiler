# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/rqt.c

## Purpose
Manages mlx5 receive queue tables (RQTs) for direct and RSS-indirect receive steering. It creates, destroys, sizes, and redirects RQT objects, including optional cross-vHCA RQ entries.

## Important APIs and Data Structures
Exports `mlx5e_rss_params_indir_init_uniform`, `mlx5e_rqt_init_direct`, `mlx5e_rqt_init_indir`, `mlx5e_rqt_size`, `mlx5e_rqt_max_num_channels_allowed_for_xor8`, `mlx5e_rqt_destroy`, `mlx5e_rqt_redirect_direct`, and `mlx5e_rqt_redirect_indir`. It operates on `struct mlx5e_rqt` and `struct mlx5e_rss_params_indir`.

## Control Flow
Direct initialization creates an RQT with one active RQN and either size one or an indirect-capable maximum size. Indirect initialization expands the software indirection table into a hardware RQN list, applying XOR hash bit inversion when requested, then creates the RQT. Redirect paths repeat the same direct or indirect translation and issue `mlx5_core_modify_rqt`.

## Dependencies
Uses `linux/mlx5/transobj.h`, mlx5 command layout macros, mlx5 core RQT create/modify/destroy commands, ethtool RSS hash constants, and device capabilities such as `cross_vhca_rqt`, `max_rqt_vhca_id`, and `log_max_rqt_size`.

## Integration Points
Used by `rss.c` to back RSS TIRs and by `rx_res.c` for per-channel direct RQTs and PTP steering. The uniform indirection helper is shared with RSS configuration paths.

## Risks
Invalid indirection entries can reference non-existent RQs; the code warns and rejects those. Cross-vHCA redirects require firmware support and bounded vHCA IDs. XOR hash handling depends on power-of-two table sizing and the bit inversion logic matching hardware expectations.

## Test/Build Signals
Build verifies mlx5 command structures and capability macros. Runtime signals include successful RQT create/modify commands, RSS indirection changes through ethtool, cross-vHCA configurations, and expected rejection of invalid table indexes or unsupported vHCA IDs.
