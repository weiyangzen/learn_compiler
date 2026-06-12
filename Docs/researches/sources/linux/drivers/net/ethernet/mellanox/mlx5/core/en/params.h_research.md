# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/params.h

## Purpose
Defines mlx5e queue parameter data structures and declares the helper API for deriving firmware queue contexts from runtime settings.

## Important APIs/Data Structures
Important structs include `mlx5e_xsk_param`, `mlx5e_rq_opt_param`, `mlx5e_cq_param`, `mlx5e_rq_param`, `mlx5e_sq_param`, `mlx5e_channel_param`, and `mlx5e_create_sq_param`. The header declares MPWRQ/UMR sizing helpers, RX linearity tests, RQ type setup, CQ/RQ/SQ/channel builders, SHAMPO helpers, LRO timeout selection, stop-room calculation, and validation.

## Control Flow
Callers initialize `mlx5e_params`, call RQ type selection/build helpers, then fill queue-specific parameter structs before opening hardware queues. Optional `mlx5e_rq_opt_param` carries XSK or per-queue RX page-size configuration into the same builders.

## Dependencies
Includes `en.h`, so it relies on mlx5e core structs, firmware context sizes, and RX fragment metadata types. It also exposes `struct netdev_queue_config` through optional queue config fields.

## Integration Points
Used broadly by normal channels, XSK channels, PTP channels, QoS SQ open, and drop RQ setup. Inline `mlx5e_params_print_info()` reports key derived RX parameters for driver diagnostics.

## Risks
The API surface is large and tightly coupled to firmware bitfield layouts. Callers must pass a zeroed parameter struct when required because builders fill selected fields but do not necessarily clear previous contents. Optional `rqo` must be handled consistently for XSK versus regular RQ calculations.

## Test/Build Signals
Compile coverage should include configurations with XDP, XSK, SHAMPO, CQE compression, and TLS/IPsec acceleration. Runtime validation comes from channel open success and expected queue sizes in diagnostics.
