# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rc.h

## Purpose
`rc.h` defines rtlwifi nominal rate indices and exposes the rate-control registration API.

## Important APIs/Data Structures
- Rate constants cover maximum B/G/A indexes, N-mode MCS7/MCS15 indexes, and AC-mode MCS7/MCS8/MCS9 indexes.
- `struct rtl_rate_priv` stores per-station rate-control private data, currently only `ht_cap`.
- `rtl_rate_control_register()` and `rtl_rate_control_unregister()` are implemented in `rc.c`.

## Control Flow
The header has no runtime flow. Constants are consumed by `rc.c` when building mac80211 TX rate series.

## Dependencies
This header relies on standard kernel integer types made available by its includers.

## Integration Points
- Included by `rc.c` and any module initialization code that registers/unregisters the rtlwifi rate-control algorithm.
- Rate constants map to mac80211/driver rate-index expectations used by TX descriptor construction.

## Risks
- Constants must stay aligned with mac80211 supported-band rate ordering and rtlwifi descriptor rate assumptions.
- `struct rtl_rate_priv` is minimal; adding fields requires auditing allocation/free and station lifetime handling.

## Test/Build Signals
- Successful build confirms registration symbols and constants are available.
- Runtime confirmation is successful `rtl_rc` registration and packet TX with valid rate control data.
