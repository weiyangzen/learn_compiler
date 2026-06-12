# Research: sources/linux/drivers/net/wireless/realtek/rtw88/sar.c

## Purpose
This file implements rtw88 SAR (Specific Absorption Rate) power-limit handling through cfg80211. It converts common cfg80211 SAR power specs into PHY power-index deltas per RF path, rate section, and SAR band, stores them in `hal->sar`, and reapplies TX power.

## Important APIs/Data Structures
- `rtw_query_sar()` returns the active SAR limit for a `struct rtw_sar_arg`, or max power when no SAR source is active.
- `rtw_sar_capa` advertises four common frequency ranges to cfg80211.
- `rtw_set_sar_specs()` validates `struct cfg80211_sar_specs`, converts each sub-spec, and applies a `struct rtw_sar`.
- Internal `rtw_sar_to_phy()` scales cfg80211 quarter-dBm power values to the chip `txgi_factor` and subtracts band/path/rate base power.

## Control Flow
Setting SAR starts with cfg80211 calling `rtw_set_sar_specs()`. The function rejects unsupported SAR types and out-of-range frequency indexes, initializes a new SAR config to max power, converts each supplied band for every RF path and rate section, then `rtw_apply_sar()` installs it. `rtw_apply_sar()` refuses to replace an existing non-none source with a different source and calls `rtw_phy_set_tx_power_level()` for the current channel.

## Dependencies
The file depends on `sar.h`, PHY power helpers, debug logging, cfg80211 SAR definitions, chip fields `max_power_index` and `txgi_factor`, and HAL power-by-rate base arrays for 2G/5G.

## Integration Points
mac80211/cfg80211 regulatory callbacks can use `rtw_sar_capa` and `rtw_set_sar_specs()`. TX power programming later calls `rtw_query_sar()` when computing final limits.

## Risks
Unit conversion is easy to get wrong because cfg80211 uses 0.25 dBm units while chip tables use a chip-specific factor. Source ownership prevents mixed SAR providers but can return `-EBUSY` if a second source attempts to override. The frequency ranges omit a band-2 index and rely on enum alignment with `RTW_SAR_BAND_NR`.

## Test/Build Signals
Signals include successful cfg80211 SAR capability registration, accepted/rejected SAR specs with expected errors, TX power reprogramming on current channel after SAR updates, and measured power reduction per band/path/rate.
