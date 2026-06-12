# Research: sources/linux/net/mac80211/airtime.c

## Purpose
`airtime.c` estimates RX, actual TX, and expected TX airtime for mac80211 frames. It maps legacy, HT, VHT, HE, and EHT rates into duration estimates for an average packet, scales them by packet length, and exposes helpers used by fairness, scheduling, and station accounting logic.

## Important APIs/Data Structures
- `ieee80211_calc_rx_airtime()` returns estimated airtime for a received frame described by `struct ieee80211_rx_status`.
- `ieee80211_calc_tx_airtime()` sums airtime over reported TX retry rates in `struct ieee80211_tx_info`.
- `ieee80211_calc_expected_tx_airtime()` estimates future TX airtime from the last station rate or from the lowest configured basic rate.
- `struct mcs_group` stores a shift and per-MCS duration table.
- `airtime_mcs_groups[]` is a generated static table for HT, VHT, HE, and EHT stream/GI/bandwidth combinations.
- Macros such as `HT_GROUP_IDX`, `VHT_GROUP_IDX`, `HE_GROUP_IDX`, and `EHT_GROUP_IDX` map rate metadata to duration table indexes.

## Control Flow
Legacy RX airtime looks up the supported-band bitrate, determines CCK versus OFDM and short preamble, and computes preamble/PLCP/SIFS plus payload time. Non-legacy RX airtime maps bandwidth, encoding, stream count, guard interval, and MCS index to an MCS group, retrieves the average-packet duration, scales by actual length, divides out fixed table precision, and adds estimated PHY overhead.

TX airtime converts TX status rates or explicit `rate_info` into a synthetic RX status structure, then reuses the RX airtime calculator. Actual TX airtime iterates retry-rate entries and multiplies each duration by retry count until an invalid rate is reached. Expected TX airtime uses a station's last recorded rate when available; for aggregated non-legacy transmission it reduces overhead according to a heuristic aggregation shift. Without a station, it falls back to the lowest configured basic rate for the VIF's channel context.

## Dependencies
- mac80211 public and private headers for rate flags, `struct ieee80211_hw`, `struct ieee80211_rx_status`, TX status, VIF, station, and channel context data.
- Supported-band bitrate tables from cfg80211/wiphy state.
- Rate flag conventions for legacy, HT, VHT, HE, EHT, bandwidth, NSS, MCS, GI, and short preamble.

## Integration Points
- Exported with `EXPORT_SYMBOL_GPL()` for RX and TX airtime calculation helpers.
- Used by mac80211 scheduling/fairness and station accounting code that needs airtime estimates.
- Consumes station `deflink.tx_stats.last_rate` and `last_rate_info` for expected airtime.
- Depends on channel context attached to a VIF for band and basic-rate fallback.

## Risks
- The table is macro-generated and index-sensitive; adding encodings, bandwidths, stream counts, or MCS values requires coordinated group counts and index macros.
- Estimates use a fixed `AVG_PKT_SIZE` and heuristic aggregation overhead, so values are approximate by design.
- Invalid rate metadata returns zero, which callers may interpret as no airtime rather than unknown airtime.
- HE/EHT GI enum values are assumed to match nl80211 definitions.
- Legacy band handling warns on 60 GHz and S1G because legacy rates do not apply there.

## Test/Build Signals
- Build failures usually indicate changed rate-info structures, enum names, or station/channel context fields.
- Unit-style checks should validate table indexes for representative HT/VHT/HE/EHT rates, including EHT 320 MHz.
- Runtime signals include nonzero airtime for valid TX/RX status, zero for invalid/unsupported rates, and stable fairness behavior under mixed-rate station traffic.
- Regression tests should cover retry chains, missing station fallback, aggregation expected-airtime heuristics, and legacy CCK short-preamble calculations.
