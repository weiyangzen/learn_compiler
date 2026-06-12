# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls.h

## Purpose

This header defines the shared mlx5e kTLS interface and per-device TLS state. It exposes capability checks, key helpers, TX/RX lifecycle hooks, RX resync helpers, stats hooks, and stub behavior when TLS support is not compiled.

## Important APIs/Data Structures

- `mlx5e_is_ktls_device`, `mlx5e_is_ktls_tx`, `mlx5e_is_ktls_rx`, and `mlx5e_ktls_type_check` gate TLS support by hardware capabilities, kernel state, and cipher type.
- `struct mlx5e_tls_sw_stats` stores atomic TX/RX TLS software counters.
- `struct mlx5e_tls_debugfs` and `struct mlx5e_tls` store debugfs, workqueue, DEK pool, TX pool, and stats state.
- Public declarations cover key creation/destruction, netdev feature build, TX/RX init cleanup, RX feature toggling, RX resync response list allocation, top-level init cleanup, and stats readout.

## Control Flow

Callers initialize the top-level TLS context if `mlx5e_is_ktls_device` is true, initialize TX and RX acceleration separately, advertise netdev features, and route TLS add/delete/resync calls to direction-specific implementations. In non-TLS builds, helpers become no-ops or return unsupported.

## Dependencies

The header depends on Linux TLS and debugfs APIs, mlx5e core types, and mlx5 crypto helpers under `CONFIG_MLX5_EN_TLS`.

## Integration Points

It is included by `ktls.c`, kTLS RX and TX implementation files, stats code, and the central acceleration shim. It also interacts with accelerated TCP steering through declarations used by RX setup.

## Risks

Capability helpers must stay aligned with both hardware support and WQE size limits, especially for RX ICOSQ operations. The stubbed disabled configuration must not accidentally advertise TLS features. Shared stats and debugfs pointers must only be used when `priv->tls` exists.

## Test/Build Signals

Build coverage should include TLS-enabled and TLS-disabled kernels. Runtime signals include correct feature advertisement, cipher rejection for unsupported TLS versions, stats availability only when TLS context exists, and safe cleanup of debugfs and workqueues.
