# Research: sources/linux/net/mac80211/spectmgmt.c

## Purpose

`spectmgmt.c` implements mac80211 spectrum-management support visible in this subset. It parses channel switch announcement information into a validated channel request and handles measurement requests by sending a refusal report. The file focuses on converting 802.11 CSA/ECSA/bandwidth elements into cfg80211 channel definitions while respecting connection mode, bandwidth limits, operating class, and HT/VHT/HE/EHT capability constraints.

## Important APIs and Data Structures

- `ieee80211_parse_ch_switch_ie()` is the main exported-internal parser for channel switch IEs. It fills `struct ieee80211_csa_ie` with count/mode/TTL/reason/channel request/max switch time data.
- `ieee80211_process_measurement_req()` handles incoming spectrum measurement requests by refusing them.
- `wbcs_elem_to_chandef()` converts a VHT wide bandwidth channel switch element to `struct cfg80211_chan_def`.
- `validate_chandef_by_ht_vht_oper()` constrains a proposed channel definition using HT/VHT operation interpretation and connection capabilities.
- `validate_chandef_by_6ghz_he_eht_oper()` constrains a proposed 6 GHz definition using HE 6 GHz and optional EHT operation structures.
- Important data structures include `struct ieee802_11_elems`, `struct ieee80211_conn_settings`, `struct ieee80211_csa_ie`, `struct cfg80211_chan_def`, `struct ieee80211_wide_bw_chansw_ie`, `struct ieee80211_bandwidth_indication`, `struct ieee80211_ext_chansw_ie`, and `struct ieee80211_msrment_ie`.

## Control Flow

`ieee80211_parse_ch_switch_ie()` begins by clearing the output `csa_ie` and selecting relevant elements from the parsed IE set. It disables secondary-channel and wide-bandwidth interpretation when the current connection mode or bandwidth limit cannot support it, and disables wide-bandwidth parsing below VHT mode.

It then prefers Extended Channel Switch Announcement data when present. If the ECSA operating class maps to a band, it records the new channel number, count, and mode; otherwise it may log and ignore the invalid operating class for protected frames. If no usable ECSA was found, it falls back to the ordinary channel switch IE. If no understood new channel number exists, it returns `1` to indicate that nothing actionable was parsed.

For mesh channel switches, it copies TTL, mesh flags, precedence value, and optional reason code. It converts the new channel number/band to frequency, looks up the channel in the wiphy, and rejects missing or disabled channels with `-EINVAL`. It then creates an initial operating chandef from the secondary channel offset, using no-HT for legacy/no-offset cases and preserving current 5/10 MHz width where applicable.

The parser captures the AP chandef, then refines a proposed `new_chandef` from EHT bandwidth indication, VHT wide bandwidth channel switch, operating class, or the initial CSA chandef. For 6 GHz it validates through synthesized HE/EHT operation data; for other bands it validates through synthesized HT/VHT operation data. If validation succeeds, the AP chandef is saved, the operational chandef is downgraded until it fits `conn->bw_limit`, and compatibility with the original CSA chandef is required. Inconsistent data returns `-EINVAL`; otherwise the final operational chandef and optional max switch time are recorded and the function returns `0`.

Measurement requests flow through `ieee80211_process_measurement_req()`, which currently refuses all requests. It calls `ieee80211_send_refuse_measurement_request()` to allocate a spectrum-management action frame, address it back to the requester/BSSID, copy the dialog token and measurement token/type, set the refused bit, and transmit it via `ieee80211_tx_skb()`.

## Dependencies

- 802.11 and cfg80211 definitions from `<linux/ieee80211.h>`, `<net/cfg80211.h>`, and `<net/mac80211.h>`.
- Internal mac80211 state from `ieee80211_i.h`, station definitions from `sta_info.h`, and WME-related includes from `wme.h`.
- Channel conversion and validation helpers: `ieee80211_channel_to_frequency()`, `ieee80211_get_channel()`, `cfg80211_chandef_create()`, `cfg80211_chandef_valid()`, `cfg80211_chandef_compatible()`, `ieee80211_operating_class_to_band()`, `ieee80211_operating_class_to_chandef()`, `ieee80211_chandef_ht_oper()`, `ieee80211_chandef_vht_oper()`, `ieee80211_chandef_he_6ghz_oper()`, `ieee80211_chandef_eht_oper()`, `ieee80211_chandef_downgrade()`, and bandwidth-limit helpers.
- SKB allocation/transmit helpers and unaligned little-endian access for puncturing data.

## Integration Points

- RX action handling in `rx.c` queues valid spectrum channel switch actions and directly calls `ieee80211_process_measurement_req()` for supported measurement requests.
- Station, IBSS, and mesh channel-switch code can call `ieee80211_parse_ch_switch_ie()` after parsing frame elements to derive a validated channel request.
- The parser uses current interface BSS configuration for preserving 5/10 MHz legacy widths and logs unsupported/inconsistent channel switch data through `sdata_info()`.
- The final `ieee80211_csa_ie` output integrates AP-requested channel data and local bandwidth-limited operational data for downstream CSA handling.
- Measurement refusal integrates with the normal management TX path through `ieee80211_tx_skb()`.

## Risks

- Channel switch parsing combines multiple overlapping IE encodings; precedence among ECSA, CSA, bandwidth indication, wide bandwidth CSA, and operating class must remain consistent.
- Invalid or unsupported operating classes are treated differently depending on whether the action is protected, so callers must pass `unprot_action` correctly.
- The parser can downgrade the operational chandef below the AP chandef to respect local bandwidth limits; downstream code must distinguish `chanreq.ap` from `chanreq.oper`.
- Compatibility failures disconnect or reject the channel switch, so overly strict interpretation can harm interoperability while overly loose interpretation can tune to an unsafe channel.
- 6 GHz validation synthesizes HE/EHT operation structures from chandef data; mistakes in control/ccfs encoding would reject valid 6 GHz/EHT switches or accept invalid ones.
- Measurement support is intentionally minimal and refuses all requests, which is spec-conservative but not feature-complete.

## Test and Build Signals

- Useful tests should cover no actionable CSA (`return 1`), disabled/unknown target channels, ECSA operating-class mapping, ordinary CSA fallback, mesh CSA parameters, secondary-channel offsets, 5/10 MHz preservation, VHT WBCS 80/160/80+80 encodings, EHT bandwidth indication with puncturing, 6 GHz HE/EHT validation, bandwidth-limit downgrades, and inconsistent chandef rejection.
- Measurement request coverage should verify refused measurement report construction, dialog token propagation, measurement token/type propagation, and correct addressing.
- Build signals include compile coverage for flexible HE/EHT operation construction, unaligned puncturing reads, and channel width enum handling. Runtime diagnostics include `WARN_ON(1)` for unexpected 320 MHz VHT validation input and `sdata_info()` messages for unsupported or inconsistent switches.
