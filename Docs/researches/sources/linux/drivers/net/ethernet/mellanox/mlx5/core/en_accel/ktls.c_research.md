# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls.c

## Purpose

This file implements the mlx5e kTLS top-level control plane. It creates TLS encryption keys, registers netdev TLS operations, advertises TX/RX TLS features, toggles RX steering, initializes RX workqueues and debugfs, and allocates the per-device TLS context.

## Important APIs/Data Structures

- `mlx5_ktls_create_key` and `mlx5_ktls_destroy_key` wrap DEK creation/destruction for TLS AES-GCM keys.
- `mlx5e_ktls_ops` provides `tls_dev_add`, `tls_dev_del`, and `tls_dev_resync` callbacks.
- `mlx5e_is_ktls_rx` and `mlx5e_ktls_build_netdev` determine and advertise hardware TLS RX/TX feature support.
- `mlx5e_ktls_set_feature_rx` creates or destroys accelerated TCP flow steering and reopens channels the first time RX TLS becomes active.
- `mlx5e_ktls_init_rx`, `mlx5e_ktls_cleanup_rx`, `mlx5e_ktls_init`, and `mlx5e_ktls_cleanup` manage TLS context, RX workqueue, and debugfs.

## Control Flow

TLS add first validates cipher type and TLS version against hardware capabilities, then dispatches to TX or RX add helpers. TLS delete dispatches by direction, and resync is accepted only for RX. Netdevice build advertises TX and RX TLS features when device capabilities permit. RX feature enable creates TCP acceleration flow steering and safely reopens channels once; disable destroys the steering tables. Top-level init allocates `struct mlx5e_tls`, records the mlx5 device, and creates debugfs.

## Dependencies

The file depends on Linux TLS APIs, debugfs, mlx5 crypto helpers, kTLS utility and TX/RX helpers, and accelerated TCP flow steering from `fs_tcp.c`. It uses capability queries from mlx5 core and excludes kdump kernels or subfunction devices where needed.

## Integration Points

It connects the kernel TLS offload API to mlx5e TX/RX-specific implementations. It also controls the TCP steering tables used by kTLS RX and exposes TLS stats state consumed by `ktls_stats.c`.

## Risks

RX feature toggling changes flow steering under `priv->state_lock` and may reopen channels; ordering bugs can disrupt active traffic. Cipher validation is intentionally narrow to TLS 1.2 AES-GCM 128/256. RX resync is asynchronous and only valid for RX contexts.

## Test/Build Signals

Runtime signals include netdevice `NETIF_F_HW_TLS_TX` and `NETIF_F_HW_TLS_RX` advertisement, successful TLS add/delete callbacks for supported ciphers, expected `-EOPNOTSUPP` for unsupported ciphers or TX resync, creation of RX workqueue, and flow-steering table creation when RX TLS is enabled.
