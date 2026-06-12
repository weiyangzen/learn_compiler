# Research: sources/linux/drivers/net/can/rockchip/rockchip_canfd-ethtool.c

## Purpose
Adds ethtool support for Rockchip CAN FD hardware timestamp information and driver-specific errata counters.

## Important APIs/Data Structures
- `enum rkcanfd_stats_type` indexes exported statistics.
- `rkcanfd_stats_strings` names `rx_fifo_empty_errors` and `tx_extended_as_standard_errors`.
- `rkcanfd_ethtool_get_strings()`, `rkcanfd_ethtool_get_sset_count()`, and `rkcanfd_ethtool_get_ethtool_stats()` implement the ethtool stats callbacks.
- `rkcanfd_ethtool_ops` also uses `can_ethtool_op_get_ts_info_hwts`.

## Control Flow
`rkcanfd_ethtool_init()` assigns the ethtool ops to the netdevice and initializes the `u64_stats_sync` sequence counter. Ettool queries request stat names/counts, then read the two counters inside a retry loop using `u64_stats_fetch_begin()` and `u64_stats_fetch_retry()`.

## Dependencies
Depends on Linux ethtool, CAN ethtool timestamp helpers, `struct rkcanfd_priv`, and `struct rkcanfd_stats` from `rockchip_canfd.h`.

## Integration Points
Called by `rkcanfd_register()` before `register_candev()`. Counters are incremented in RX and TX paths when erratum workarounds detect empty FIFO headers or extended-frame-as-standard corruption.

## Risks
The stats array and enum must remain in lockstep. Because the counters are exported to userspace, renaming strings can break monitoring scripts. Correct sequence-counter use matters on 32-bit platforms.

## Test/Build Signals
Build should catch mismatches with `struct rkcanfd_stats`. Runtime validation is `ethtool -S canX` showing both named counters and `ethtool -T canX` reporting hardware timestamp support through the CAN helper.
