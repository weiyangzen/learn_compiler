# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/channels.c

## Purpose
Provides small channel collection helpers for RQ lookup, XSK/PTP queue identification, and bulk Dynamic Interrupt Moderation changes.

## Important APIs/Data Structures
- `mlx5e_channels_get_num()` returns channel count.
- `mlx5e_channels_is_xsk()`, `mlx5e_channels_get_regular_rqn()`, `mlx5e_channels_get_xsk_rqn()`, and `mlx5e_channels_get_ptp_rqn()` expose RQ numbers.
- `mlx5e_channels_rx_change_dim()`, `mlx5e_channels_tx_change_dim()`, and toggle helpers apply DIM changes across channels and traffic classes.

## Control Flow
Accessor functions validate channel index with `WARN_ON_ONCE`, read channel or PTP state, and return RQN/VHCA identifiers. DIM functions iterate channels, and TX paths nest over active DCB traffic classes. Toggle helpers disable then re-enable DIM only for queues where DIM is active.

## Dependencies
Depends on `en.h`, channel/RQ/SQ structures, DIM helpers from `en/dim.h`, PTP state from `en/ptp.h`, and DCB TC count helpers.

## Integration Points
Used by ethtool, flow steering, XSK, and configuration paths that need queue identifiers or coalescing mode changes.

## Risks
Index validation warns but still dereferences, so callers must pass valid indices. DIM bulk changes stop at the first error and may leave earlier queues updated while later queues remain unchanged.

## Test/Build Signals
Compile with mlx5e channels and DIM support. Runtime signals include correct RQN reporting for regular/XSK/PTP queues and successful coalescing/DIM updates across all channels.
