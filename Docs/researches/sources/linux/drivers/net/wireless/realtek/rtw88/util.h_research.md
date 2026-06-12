# Research: sources/linux/drivers/net/wireless/realtek/rtw88/util.h

## Purpose
This header declares rtw88 utility iteration helpers and provides inline/macros for atomic mac80211 iteration and extracting BSSID from an 802.11 header.

## Important APIs/Data Structures
- `rtw_iterate_vifs_atomic`, `rtw_iterate_stas_atomic`, `rtw_iterate_keys`, and `rtw_iterate_keys_rcu` wrap mac80211 iteration APIs using `rtwdev->hw`.
- `rtw_iterate_vifs()` and `rtw_iterate_stas()` are non-atomic helper declarations implemented in `util.c`.
- `get_hdr_bssid()` returns `addr1`, `addr2`, or `addr3` depending on ToDS/FromDS bits.

## Control Flow
The only inline control flow is `get_hdr_bssid()`, which selects BSSID based on frame direction: ToDS uses `addr1`, FromDS uses `addr2`, and independent/IBSS-style frames use `addr3`.

## Dependencies
The header depends on mac80211 frame helper macros and common `struct rtw_dev`/`struct ieee80211_hdr` definitions from surrounding includes.

## Integration Points
RX address matching uses `get_hdr_bssid()`. WoW, key, station, and vif management paths use the iteration wrappers to keep common code concise and consistent.

## Risks
`get_hdr_bssid()` does not handle four-address WDS semantics specially beyond ToDS priority; callers must ensure the simplified BSSID extraction matches their frame class. Atomic iterator macros run callbacks in atomic context, so callbacks must not sleep.

## Test/Build Signals
Signals include successful compilation of utility users, correct RX BSSID matching for AP/station frames, and no sleep-in-atomic warnings from callbacks passed to the atomic macros.
