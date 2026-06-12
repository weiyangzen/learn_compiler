# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/stats.h

## Purpose
`stats.h` declares common rtlwifi receive-statistics helpers and the constants that control RSSI/link-quality smoothing windows.

## Important APIs/data structures
- Window-size constants:
  - `PHY_RSSI_SLID_WIN_MAX`: 100 samples.
  - `PHY_LINKQUALITY_SLID_WIN_MAX`: 20 samples.
  - `PHY_BEACON_RSSI_SLID_WIN_MAX`: 10 samples.
- Smoothing constant:
  - `RX_SMOOTH_FACTOR`: 20.
- Function declarations:
  - `rtl_query_rxpwrpercentage()`
  - `rtl_evm_db_to_percentage()`
  - `rtl_signal_scale_mapping()`
  - `rtl_process_phyinfo()`

## Control flow
- This header has no executable flow. It defines the compile-time contract for callers that parse RX PHY status and want common signal smoothing/translation.

## Dependencies
- Requires kernel integer types and `struct ieee80211_hw` / `struct rtl_stats` declarations from surrounding rtlwifi includes.
- Implemented by `stats.c`.

## Integration points
- Included by chip-specific RX descriptor/PHY parsing files.
- Constants configure sliding-window behavior inside `stats.c`.
- Exported helper declarations are shared across rtlwifi bus/chip modules.

## Risks
- Changing window sizes or `RX_SMOOTH_FACTOR` affects user-visible signal responsiveness and stability across all rtlwifi devices using this common code.
- Prototype drift from `stats.c` breaks builds for chip modules.
- The beacon RSSI window constant is declared here even though this file’s paired implementation does not use it directly.

## Test/build signals
- Successful module compilation confirms declarations match `stats.c`.
- Runtime validation is indirect: RSSI, link quality, and per-path statistics should update smoothly during RX traffic.
- Any missing-symbol errors for `rtl_*percentage`, `rtl_signal_scale_mapping`, or `rtl_process_phyinfo` indicate integration breakage.
