# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/cfp.c

## Purpose

`cfp.c` provides Channel, Frequency, and Power helper logic plus rate-table conversion utilities for mwifiex. It maps firmware rate indexes and HT/VHT metadata to data rates, selects supported rate arrays by band and mode, translates cfg80211 scan rate masks, resolves channel/frequency entries from wiphy band tables, and maps firmware region codes to country strings.

## Important APIs/Data Structures

- Static rate arrays define supported and ad-hoc rates for B, G, BG, A, and N modes: `supported_rates_*`, `adhoc_rates_*`, and `supported_rates_n`.
- `mwifiex_data_rates`, `mcs_rate`, `ac_mcs_rate_nss1`, and `ac_mcs_rate_nss2` implement legacy, HT, and VHT rate lookup tables.
- `region_code_index` is an exported array of firmware region codes; `region_code_mapping_t` maps selected codes to cfg80211 country strings.
- `mwifiex_11d_code_2_region()` converts firmware regulatory code to a three-byte country string.
- `mwifiex_index_to_data_rate()` and `mwifiex_index_to_acs_data_rate()` convert firmware rate indexes plus HT/VHT info into rate values.
- `mwifiex_get_active_data_rates()`, `mwifiex_get_supported_rates()`, and `mwifiex_get_rates_from_cfg80211()` populate rate arrays for association, scan, or current connection contexts.
- `mwifiex_get_cfp()` returns `priv->cfp` populated from the active wiphy channel table.
- `mwifiex_is_rate_auto()` checks bitmap-rate selection state; `mwifiex_adjust_data_rate()` maps received rate info into histogram indexes.

## Control Flow

Rate conversion first distinguishes VHT, HT, and legacy formats. VHT handling decodes MCS, bandwidth, guard interval, and NSS from firmware fields and selects NSS1/NSS2 VHT tables. HT handling selects 20/40 MHz and long/short GI rows, with special handling for MCS32. Legacy handling bounds the index and returns from `mwifiex_data_rates`.

Supported-rate selection branches by interface mode. Station and P2P client modes use `adapter->config_bands`; ad-hoc mode uses `adapter->adhoc_start_band`. Each branch copies the matching static rate array using `mwifiex_copy_rates()`.

Channel lookup in `mwifiex_get_cfp()` converts the driver band to 2.4 GHz or 5 GHz, selects `priv->wdev.wiphy->bands[...]`, skips disabled channels, matches by frequency or channel number, and stores channel, center frequency, and max power in `priv->cfp`.

## Dependencies

This file includes `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, and `cfg80211.h`. It depends on cfg80211 wiphy band/channel structures, driver band macros, firmware rate format definitions, adapter capability flags such as `is_hw_11ac_capable`, MCS support state, and utility helpers such as `mwifiex_copy_rates()` and `mwifiex_band_to_radio_type()`.

## Integration Points

- `cfg80211.c` and command handlers use these helpers when advertising rates, parsing cfg80211 scan masks, reporting station rates, and resolving channel definitions.
- `cmdevt.c` uses `region_code_index` while parsing hardware spec responses and normalizing firmware region codes.
- Histogram/debug paths rely on `mwifiex_adjust_data_rate()` to keep rate counters within declared array bounds.
- Firmware association and scan preparation rely on returned rate arrays matching current band and BSS mode.

## Risks

Rate tables are hand-coded and tightly coupled to firmware encodings; mistakes in bit interpretation can report wrong rates or choose invalid fixed-rate masks. `mwifiex_get_cfp()` depends on `priv->wdev.wiphy` and band pointers being initialized; missing bands return null and only log. Several band combinations collapse to shared rate arrays, so new band/capability additions must update switch statements carefully. `mwifiex_is_rate_auto()` treats more than one nonzero bitmap word as auto, which may not capture all fixed multi-rate policies.

## Test/Build Signals

Build signals include successful references from cfg80211 and command code to rate and region helpers. Runtime signals include correct advertised supported rates per band, successful scan requests with cfg80211 rate masks, correct station bitrate reporting for legacy/HT/VHT, valid channel lookup for both frequency and channel-number queries, and stable histogram rate indexes without out-of-bounds counters.
