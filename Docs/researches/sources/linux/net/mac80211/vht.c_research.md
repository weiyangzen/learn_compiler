# Research: sources/linux/net/mac80211/vht.c

## Purpose

`vht.c` handles Very High Throughput capability negotiation and runtime operating-mode changes for mac80211 stations. It also contains helpers that now span HT/VHT/HE/EHT bandwidth and NSS decisions, MU group updates, and VHT MCS mask derivation.

## Important APIs and Data Structures

- Capability APIs include `ieee80211_apply_vhtcap_overrides()`, `ieee80211_vht_cap_ie_to_sta_vht_cap()`, and `ieee80211_get_vht_mask_from_cap()`.
- Bandwidth/NSS APIs include `_ieee80211_sta_cap_rx_bw()`, `ieee80211_sta_cap_chan_bw()`, `ieee80211_sta_rx_bw_to_chan_width()`, `_ieee80211_sta_cur_vht_bw()`, and `ieee80211_sta_init_nss()`.
- Runtime operation APIs include `__ieee80211_vht_handle_opmode()`, `ieee80211_vht_handle_opmode()`, `ieee80211_process_mu_groups()`, and exported `ieee80211_update_mu_groups()`.
- Main state is stored in `struct link_sta_info`, `struct ieee80211_sta_vht_cap`, `struct ieee80211_sta_ht_cap`, HE/EHT capability blocks, `struct ieee80211_bss_conf`, and `struct sta_opmode_info`.

## Control Flow

VHT capability setup starts from peer IEs, verifies local HT/VHT support, optionally applies managed-station user overrides, intersects local and peer capability bits, restricts RX/TX MCS maps per spatial stream, rejects invalid all-unsupported RX maps, computes current maximum bandwidth, and updates aggregate limits. Bandwidth helpers then combine HT/VHT/HE/EHT capabilities, operating channel width, TDLS constraints, and OMI RX/TX limits.

Operating-mode notifications parse NSS and channel-width bits, reject unsupported beamforming-type notifications, clamp NSS to capability, update station bandwidth, notify cfg80211 of opmode changes, recalculate minimum chandef, and trigger rate-control updates. MU group processing compares received or driver-supplied group membership/position against link state and notifies the driver when it changes.

## Dependencies

The file depends on IEEE 802.11 capability definitions, public mac80211 structures, internal `ieee80211_i.h`, `rate.h`, cfg80211 station opmode notification, RCU-protected link config access, and rate control update hooks. It also relies on helper macros for VHT/HE/EHT MCS maps, OMI fields, TDLS station flags, and MLO link IDs.

## Integration Points

MLME association and station setup use VHT capability conversion. Rate control consumes the `IEEE80211_RC_NSS_CHANGED` and `IEEE80211_RC_BW_CHANGED` flags produced by opmode handling. Channel context recalculation depends on updated station bandwidth. Drivers may call `ieee80211_update_mu_groups()` to synchronize MU-MIMO group state into a VIF link.

## Risks

Capability intersection is bit-dense and endian-sensitive; mistakes can advertise unsupported beamforming, STBC, MCS, or bandwidth combinations. HE/EHT logic is folded into helpers with VHT names, increasing maintenance risk. OMI handling intentionally models RX/TX constraints differently, so simplifying it can affect power-save transitions and channel contexts. The listed source includes duplicated-looking text around SU beamformee capability and an extra opening brace in `_ieee80211_sta_cur_vht_bw()`, which should be treated as build-risk evidence for this snapshot.

## Test and Build Signals

Build signals include compilation with VHT, HE, EHT, TDLS, NAN, MLO, and rate-control configurations. Runtime signals include correct association capability results, no invalid `rx_mcs_map` use, expected station NSS/bandwidth after opmode notifications, cfg80211 opmode notifications with accurate fields, MU group notifications only on real changes, and rate-control updates when NSS or bandwidth changes.
