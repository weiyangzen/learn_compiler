# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_stats.c

## Purpose

This file exposes mlx5e kTLS software counters through the driver's ethtool statistics interface. It reports TLS TX/RX context creation and deletion plus TX pool allocation/free counters.

## Important APIs/Data Structures

- `mlx5e_ktls_sw_stats_desc` maps stat names to fields in `struct mlx5e_tls_sw_stats`.
- `mlx5e_ktls_get_count` returns the number of TLS counters when `priv->tls` exists.
- `mlx5e_ktls_get_strings` appends TLS counter names to the ethtool string buffer.
- `mlx5e_ktls_get_stats` reads atomic TLS counters and appends values to the ethtool data buffer.

## Control Flow

Each public function first checks `priv->tls`. If TLS state is absent, it returns no counters. Otherwise count/string/stat requests iterate over the descriptor array and read atomic64 fields by offset.

## Dependencies

The file depends on ethtool helpers, mlx5e stats helpers, socket headers, and `en_accel/ktls.h` for the TLS stats structure. It includes `fpga/sdk.h`, matching surrounding mlx5e stats dependencies.

## Integration Points

The mlx5e ethtool stats collection path calls these functions when assembling driver statistics. kTLS TX and RX implementation files increment the counters stored in `priv->tls->sw_stats`.

## Risks

Descriptor offsets must match `struct mlx5e_tls_sw_stats`; adding or reordering stats requires updating this descriptor table. Because the code silently emits nothing when TLS is uninitialized, stats consumers must not assume these counters are always present.

## Test/Build Signals

Runtime signals include ethtool counter names appearing on TLS-capable devices after TLS init, `tx_tls_ctx` and `rx_tls_ctx` increasing on context add, deletion counters increasing on close, and pool counters reflecting TX pool activity.
