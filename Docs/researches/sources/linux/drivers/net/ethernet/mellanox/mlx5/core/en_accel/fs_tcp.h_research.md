# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/fs_tcp.h

## Purpose

This header declares the TCP acceleration flow-steering interface used by mlx5e kTLS RX. It also provides no-op or unsupported stubs when TLS support is not compiled.

## Important APIs/Data Structures

- `mlx5e_accel_fs_tcp_create` and `mlx5e_accel_fs_tcp_destroy` manage the accelerated TCP steering tables.
- `mlx5e_accel_fs_add_sk` adds a per-socket TCP flow rule that targets a TIR and optionally carries a flow tag.
- `mlx5e_accel_fs_del_sk` removes a previously installed socket rule.
- The interface operates on `struct mlx5e_flow_steering`, `struct sock`, `struct mlx5_flow_handle`, and mlx5 TIR numbers.

## Control Flow

With `CONFIG_MLX5_EN_TLS`, callers create the tables before installing per-socket rules and destroy them when TLS RX acceleration is disabled. Without TLS, creation and destruction succeed as no-ops, while per-socket rule add returns `-EOPNOTSUPP`.

## Dependencies

The header depends on `en/fs.h` for mlx5e flow-steering types and on socket and flow handle types provided through included kernel headers. Conditional compilation is driven by `CONFIG_MLX5_EN_TLS`.

## Integration Points

kTLS RX feature setup calls the table lifecycle functions, and kTLS RX socket setup calls the per-socket rule functions to steer traffic. The implementation in `fs_tcp.c` integrates with TTC flow steering.

## Risks

Consumers must handle the stubbed `-EOPNOTSUPP` path when TLS support is absent. Rule handles returned by `mlx5e_accel_fs_add_sk` must be retained and deleted exactly once to avoid stale steering entries.

## Test/Build Signals

Build signals include both TLS-enabled and TLS-disabled configurations. Runtime signals are table creation when RX TLS is enabled and clean socket rule cleanup during TLS context deletion.
