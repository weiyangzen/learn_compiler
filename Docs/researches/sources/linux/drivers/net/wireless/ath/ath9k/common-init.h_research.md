# Research: sources/linux/drivers/net/wireless/ath/ath9k/common-init.h

## Purpose
`common-init.h` declares the shared ath9k common initialization helpers for channels, rates, HT capabilities, and chainmask reload.

## Important APIs/Data Structures
- Declares `ath9k_cmn_init_channels_rates()`, `ath9k_cmn_setup_ht_cap()`, and `ath9k_cmn_reload_chainmask()`.
- APIs operate on `struct ath_common`, `struct ath_hw`, and `struct ieee80211_sta_ht_cap`.

## Control Flow
- This header has no runtime control flow; it provides prototypes implemented in `common-init.c`.

## Dependencies
- Included from `common.h`; relies on surrounding declarations for ath9k and mac80211 types.

## Integration Points
- Used by device setup code to publish channel/rate/HT support to mac80211.
- Chainmask reload API is an integration point for hardware or configuration changes affecting MCS support.

## Risks
- Prototype drift impacts initialization callers.
- Callers must ensure hardware capabilities and chainmasks are initialized before invoking these helpers.

## Test/Build Signals
- Compile-time use validates declarations.
- Runtime signals are correct wiphy band/rate registration and HT capability reporting.
