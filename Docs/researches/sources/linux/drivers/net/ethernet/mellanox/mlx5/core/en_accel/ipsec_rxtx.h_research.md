# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_rxtx.h

## Purpose

This header defines the IPsec RX/TX data-path interface for mlx5e. It provides metadata parsing macros, per-packet TX state, feature-check helpers, checksum/eseg helpers, and stubs for non-IPsec builds.

## Important APIs/Data Structures

- `MLX5_IPSEC_METADATA_MARKER`, `MLX5_IPSEC_METADATA_SYNDROM`, and `MLX5_IPSEC_METADATA_HANDLE` parse CQE flow-table metadata into marker, syndrome, and SA handle fields.
- `struct mlx5e_accel_tx_ipsec_state` carries XFRM offload pointer, XFRM state pointer, trailer length, and padding length across TX phases.
- Declarations include TX SKB handling, TX WQE trailer handling, RX SKB handling, IV setting, eswitch metadata creation, and eseg metadata building.
- `mlx5e_ipsec_feature_check` disables checksum and GSO features for non-offloaded software IPsec.
- `mlx5e_ipsec_txwqe_build_eseg_csum` sets checksum flags for IPsec WQEs.

## Control Flow

RX code first uses `mlx5_ipsec_is_rx_flow` to test CQE metadata and then calls RX SKB handling. TX code uses feature checks before segmentation/checksum decisions, then calls the declared helpers through `en_accel.h`. When IPsec is disabled at build time, inline stubs return safe disabled behavior.

## Dependencies

The header depends on Linux SKB and XFRM types, mlx5e core definitions, TX/RX helpers, mlx5 CQE layouts, and netdevice feature flags. It is gated by `CONFIG_MLX5_EN_IPSEC`.

## Integration Points

The generic TX path, RX CQE path, and netdevice feature-check path include this header to apply IPsec-specific behavior. Flow steering and eswitch code also rely on the shared metadata layout.

## Risks

The metadata bit layout is a cross-file hardware contract; changes must stay synchronized with flow-steering rules that write metadata and RX paths that consume it. Feature checks must avoid enabling checksum/GSO for software IPsec packets that hardware cannot parse.

## Test/Build Signals

Build coverage should include IPsec-enabled and disabled configurations. Runtime signals include correct CQE metadata detection, checksum offload on IPsec WQEs, and feature masking for non-offloaded IPsec SKBs.
