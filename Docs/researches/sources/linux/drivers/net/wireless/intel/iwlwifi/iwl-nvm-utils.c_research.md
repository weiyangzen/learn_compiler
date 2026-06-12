# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-nvm-utils.c

## Purpose
`iwl-nvm-utils.c` contains reusable helpers for transforming parsed NVM data into mac80211 supported-band channel lists and HT capabilities. It is shared by the broader NVM parser rather than owning format-specific parsing itself.

## Important APIs/Data Structures
- `iwl_init_sband_channels()` assigns the contiguous subset of `data->channels` matching an `nl80211_band` to an `ieee80211_supported_band`.
- `iwl_init_ht_hw_capab()` fills `struct ieee80211_sta_ht_cap` based on SKU capability bits, module parameters, RF chain masks, HT parameters from config, RX mode, and desired band.
- Local constants define highest supported HT rates for 20 MHz and 40 MHz.

## Control Flow
`iwl_init_sband_channels()` advances through the already sorted channel array until the requested band begins, points `sband->channels` at that location, then counts contiguous entries for the band. `iwl_init_ht_hw_capab()` first collapses TX/RX chain masks to counts, exits with `ht_supported = false` if HT is disabled or unsupported, then sets STBC/LDPC/A-MSDU/AMPDU/MCS/rate/width fields.

## Dependencies
The file depends on `iwl-drv.h`, `iwl-modparams.h`, `iwl-nvm-utils.h`, cfg80211/mac80211 capability structures, and transport/config data.

## Integration Points
`iwl-nvm-parse.c` calls these helpers while creating 2.4, 5, and 6 GHz supported bands. Capability output is consumed by mac80211 during hardware registration and by HE 6 GHz capability derivation in the parser.

## Risks
`iwl_init_sband_channels()` assumes `data->channels` is sorted by band; if the parser changes ordering, supported bands can point at wrong slices. HT capability output depends on module parameters and SKU MIMO disablement, so inconsistent chain masks can over-advertise MCS support. The helper treats 12K A-MSDU as 16K receive-buffer order elsewhere, which must stay consistent with transport buffer sizing.

## Test/Build Signals
Build validates exported symbols. Runtime signals include correct per-band channel counts, expected HT capability bits in `iw phy`, and no WARN from unsupported highest-rate masks.
