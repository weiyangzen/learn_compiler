# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-hwtstamp.c

## Purpose
This file implements hardware timestamp programming for the XGBE MAC. It initializes the timestamp counter, updates timestamp time/addend registers, extracts Rx and Tx timestamps, handles one outstanding Tx timestamp skb, and applies user hwtstamp filter settings.

## Important APIs and Data Structures
- `xgbe_set_tstamp_time()`, `xgbe_update_tstamp_time()`, and `xgbe_update_tstamp_addend()` write the MAC timestamp registers and poll command-complete bits.
- `xgbe_get_tstamp_time()` returns the MAC system time in nanoseconds.
- `xgbe_get_tx_tstamp()` reads Tx timestamp registers, including the version-data workaround for register read order.
- `xgbe_get_rx_tstamp()` parses Rx context descriptors and marks packet metadata when a valid timestamp is present.
- `xgbe_prep_tx_tstamp()` owns `pdata->tx_tstamp_skb` and sets `SKBTX_IN_PROGRESS` for timestamped Tx packets.
- `pdata->tstamp_config`, `pdata->tstamp_addend`, and `pdata->tstamp_lock` are the main state fields.

## Control Flow
Timestamp initialization in `xgbe_init_ptp()` chooses speed-specific correction registers, enables timestamping with fine updates and nanosecond accuracy, selects 50 MHz or 125 MHz increment constants from version data, computes the addend from `pdata->ptpclk_rate`, writes the addend, and initializes system time from `ktime_get_real_ts64()`.

User hwtstamp changes enter through `xgbe_set_hwtstamp_settings()`. The function validates Tx mode and Rx filter, constructs `MAC_TSCR` bits for all supported PTP/NTP filter classes, programs the MAC, and stores the accepted config. Tx completion timestamp delivery is deferred to `xgbe_tx_tstamp()` work, which sends `skb_tstamp_tx()` if the hardware timestamp was captured and then frees the held skb.

## Dependencies
The implementation depends on XGMAC register access macros, timestamp bitfield definitions, `struct kernel_hwtstamp_config`, skb timestamp helpers, and `NSEC_PER_SEC` conversions. It also depends on `pdata->vdata` flags for Tx timestamp read order and PTP clock frequency interpretation.

## Integration Points
- `xgbe-ptp.c` calls these helpers from PHC `adjfine`, `adjtime`, `gettimex64`, and `settime64`.
- Packet Tx/Rx paths consume `xgbe_prep_tx_tstamp()`, `xgbe_get_tx_tstamp()`, `xgbe_get_rx_tstamp()`, and the `tx_tstamp_work`.
- `xgbe-ethtool.c` reports timestamp capability, while netdev hwtstamp ops use get/set settings.
- `xgbe-main.c` registers the PTP clock after netdev registration when PTP support is reachable.

## Risks
The MAC command-complete loops are timeout based and hardware-facing; incorrect register sequencing can silently leave time or addend stale. Only one Tx timestamp skb can be outstanding, so concurrent timestamped sends are intentionally dropped from hardware timestamping. The `xgbe_update_tstamp_time()` timeout check uses `count < 0` on an `int` loop, while adjacent helpers use `!count`; this pattern should be treated carefully if touched. Rx timestamp parsing assumes the descriptor is a valid timestamp context descriptor.

## Test and Build Signals
Build signals include hwtstamp and PTP kernel APIs matching the function prototypes. Runtime validation should include `SIOCSHWTSTAMP` or `ethtool -T`, Tx and Rx PTP packet timestamping, PHC time reads after initialization, clock adjustment through `phc2sys`/`testptp`, and timestamp behavior across supported link speeds.
