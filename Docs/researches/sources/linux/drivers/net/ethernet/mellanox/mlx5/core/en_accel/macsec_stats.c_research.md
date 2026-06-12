# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/macsec_stats.c

## Purpose
`macsec_stats.c` registers an ethtool stats group for mlx5 MACsec hardware flow-steering counters. It reports RX/TX packet, byte, and drop counters when MACsec offload context and hardware support are present.

## Important APIs/Data Structures
- `mlx5e_macsec_hw_stats_desc[]` lists eight `struct mlx5_macsec_stats` fields exposed through ethtool.
- `NUM_MACSEC_HW_COUNTERS` is the exported counter count when enabled.
- `macsec_hw` stats group operations implement count, string fill, stats fill, and no-op update.
- `mlx5_macsec_fs_get_stats()` and `mlx5_macsec_fs_get_stats_fill()` provide and refresh the counter storage.

## Control Flow
The stats group returns zero counters if `priv->macsec` is absent or the device is not a MACsec-capable device. For capable devices, string fill emits each descriptor format name. Stats fill refreshes MACsec flow-steering stats, reads each descriptor from the returned `struct mlx5_macsec_stats`, and appends values to the ethtool data buffer.

## Dependencies
This file depends on `en.h` stats group macros, `<linux/ethtool.h>`, `macsec.h`, mlx5 MACsec capability checks, and the MACsec flow-steering stats API behind `priv->mdev->macsec_fs`.

## Integration Points
The `MLX5E_DEFINE_STATS_GRP(macsec_hw, 0)` macro makes this group available to mlx5e stats aggregation. The counters correspond to rules installed by MACsec flow steering in `macsec.c` and `lib/macsec_fs.h`.

## Risks
Stats access assumes `priv->mdev->macsec_fs` is initialized whenever `priv->macsec` exists and the device reports MACsec capability. Counter names and field descriptors must stay synchronized with `struct mlx5_macsec_stats`. The update callback is empty, so fill must do the refresh work.

## Test/Build Signals
Build signals include availability of `struct mlx5_macsec_stats` and stats group macros. Runtime signals include ethtool showing exactly eight MACsec hardware counters on capable/offloaded devices, no MACsec counters on unsupported devices, and counter increments for encrypted/decrypted traffic and drop paths.
