# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_stats.c

## Purpose

This file defines mlx5e ethtool statistics groups for IPsec hardware and software counters. It exposes packet, byte, drop, and software error counters through the driver's stats framework.

## Important APIs/Data Structures

- `mlx5e_ipsec_hw_stats_desc` describes hardware-facing counters in `struct mlx5e_ipsec_hw_stats`.
- `mlx5e_ipsec_sw_stats_desc` describes atomic software counters in `struct mlx5e_ipsec_sw_stats`.
- `NUM_IPSEC_HW_COUNTERS` and `NUM_IPSEC_SW_COUNTERS` derive group sizes.
- Stats group operations are generated with `MLX5E_DECLARE_STATS_GRP_OP_*` macros for count, update, string fill, and value fill.

## Control Flow

The stats framework asks each group for counter count, strings, and values. If `priv->ipsec` is absent, both groups return zero or no data. Hardware stats are refreshed by `mlx5e_accel_ipsec_fs_read_stats`, while software stats are read atomically from the IPsec context.

## Dependencies

The file depends on ethtool stat helpers, mlx5e stats macros, and shared IPsec structures from `ipsec.h`. Hardware counter values depend on flow-steering counter reads implemented in `ipsec_fs.c`.

## Integration Points

It plugs IPsec counters into the mlx5e ethtool statistics path. Data-path files increment software counters on drop conditions, and flow-steering code fills hardware counters before stats are read.

## Risks

Counter descriptors must match the struct fields exactly; an offset mismatch would report wrong values. The hardware update path is a no-op when no IPsec context exists, so callers must tolerate absent counters on unsupported devices.

## Test/Build Signals

Runtime signals include ethtool showing IPsec counter names when IPsec is initialized, drop counters increasing for SADB miss or trailer failures, and hardware packet/byte counters increasing for offloaded SAs.
