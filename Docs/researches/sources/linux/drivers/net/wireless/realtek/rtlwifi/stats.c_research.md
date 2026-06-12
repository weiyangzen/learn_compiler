# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/stats.c

## Purpose
`stats.c` provides common rtlwifi receive-signal conversion and smoothing logic. It converts raw power/EVM measurements into percentages or dBm-like values, updates UI RSSI/link-quality sliding windows, smooths per-station PWDB, and stores per-path RSSI/SNR/EVM/CFO statistics.

## Important APIs/data structures
- Exported helpers:
  - `rtl_query_rxpwrpercentage()`
  - `rtl_evm_db_to_percentage()`
  - `rtl_signal_scale_mapping()`
  - `rtl_process_phyinfo()`
- Internal helpers:
  - `rtl_translate_todbm()`
  - `rtl_process_ui_rssi()`
  - `rtl_update_rxsignalstatistics()`
  - `rtl_process_pwdb()`
  - `rtl_process_ui_link_quality()`
- Key state:
  - `struct rtl_stats` per-packet PHY/RX status.
  - `rtlpriv->stats` global driver statistics and sliding windows.
  - `struct rtl_sta_info::rssi_stat` for peer-specific smoothed PWDB.

## Control flow
- `rtl_query_rxpwrpercentage()` maps antenna power in dBm-like units to 0-100, clamping very low or invalid-high values to zero and nonnegative values to 100.
- `rtl_evm_db_to_percentage()` converts negative EVM dB values to a 0-100 percentage by clamping to 0-33 dB and multiplying by three.
- `rtl_signal_scale_mapping()` remaps raw percentage-like signal values into a nonlinear UI-oriented scale.
- `rtl_process_phyinfo()` exits unless the packet matches the current BSSID, then updates RSSI, PWDB, and link-quality statistics.
- `rtl_process_ui_rssi()` only processes packets to self or beacons, maintains a 100-sample RSSI window, updates display signal strength, and smooths per-RF-path RSSI/SNR/EVM/CFO for non-CCK packets.
- `rtl_process_pwdb()` looks up station state under RCU when not in station mode, smooths undecoded PWDB either per-station or globally, and updates receive signal power smoothing.
- `rtl_process_ui_link_quality()` maintains a 20-sample EVM/link-quality window and per-stream EVM percentages.

## Dependencies
- `wifi.h` for `rtl_priv`, PHY/mac80211 state, RF path constants, station lookup, and driver statistics structures.
- `stats.h` for window sizes and smoothing factor.
- Linux export support for helper symbols used by chip-specific RX paths.
- RCU protection around `rtl_find_sta()` and station private data access.

## Integration points
- Chip-specific RX PHY parsers, including `rtl8821ae/trx.c`, call `rtl_process_phyinfo()` after populating `struct rtl_stats`.
- Exported conversion helpers are used by hardware-specific PHY status decoders.
- Updated `rtlpriv->stats` values feed debug/statistics reporting, roaming/beacon behavior, and user-visible signal metrics.

## Risks
- Smoothing assumes packet status fields are fully initialized by callers; stale or default zeros can bias long sliding windows.
- `rtl_process_pwdb()` uses per-station private data only when not in station mode, so behavior differs by interface type.
- Signal mapping is heuristic and user-interface oriented, not a direct physical measurement.
- Link-quality processing skips packets with zero `signalquality`, which can hide persistent low/invalid quality readings.
- RCU lookup protects station access, but callers must ensure `pstatus->psaddr` is valid.

## Test/build signals
- Exported symbols must resolve for chip-specific modules.
- Runtime signals include stable RSSI/link-quality updates during association, beacon reception, and data traffic.
- Per-path statistics such as `rx_snr_db`, `rx_evm_dbm`, `rx_cfo_short`, and `rx_cfo_tail` should update on non-CCK RX.
- Build warnings around exported symbols or struct member names indicate drift between common stats code and rtlwifi data structures.
