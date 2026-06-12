# Research: sources/linux/net/mac80211/sta_info.h

## Purpose
`sta_info.h` defines mac80211's internal station model: station flags, aggregation state, fast TX/RX caches, mesh station state, RX/TX/stat counters, fragment cache, link-specific station data, removed-link statistics, and the central `struct sta_info`. It also declares the station lifecycle, lookup, power-save, stats, airtime, and multi-link APIs implemented by `sta_info.c` and used throughout mac80211.

## Important APIs/data structures
- `enum ieee80211_sta_info_flags` defines authentication, association, authorization, MFP, TDLS, power-save, BA-blocking, inserted, rate-control, encryption, and fast-path related flags.
- `struct tid_ampdu_tx`, `struct tid_ampdu_rx`, and `struct sta_ampdu_mlme` track per-TID aggregation session state, timers, pending queues, dialog tokens, and start/stop work.
- `struct airtime_info` tracks per-AC airtime, deficit scheduling, and AQL pending/limit state.
- `struct ieee80211_fast_tx` and `struct ieee80211_fast_rx` cache per-station fast-path header/key/device data.
- `struct link_sta_info` holds link MAC address, hash node, per-link keys, RX/TX/status stats, bandwidth constraints, debugfs state, and the public `ieee80211_link_sta`.
- `struct sta_info` combines global identity, RCU/list/hash nodes, `ieee80211_sta`, flags, locks, power-save queues, sequence tracking, airtime, aggregation, mesh state, TDLS chandef, fragment cache, default link and MLO link pointers.
- Inline flag helpers protect direct flag mutations for state flags, which are controlled by state transitions.
- `sta_stats_encode_rate()` packs RX rate encoding details for legacy, HT, VHT, HE, EHT, and UHR into a compact `u32`.

## Control flow
The header shapes control flow by separating externally mutable station state from state-machine-controlled flags. Callers allocate, insert, move state, recalculate TIM, destroy, flush, and query stations through declared APIs. The RCU lookup macros walk rhashtable entries by station or link address. Link APIs allow an inserted MLD station to allocate, activate, remove, or free per-link station information while keeping public and private link pointers paired.

## Dependencies
The header includes Linux list/types/workqueue/average/bitfield/etherdevice/rhashtable/u64-stats primitives and `key.h`. It depends on mac80211 public structures such as `ieee80211_sta`, `ieee80211_link_sta`, `ieee80211_rx_status`, `station_info`, `rate_info`, and cfg80211/nl80211 enums that are provided through surrounding mac80211 headers.

## Integration points
Nearly every mac80211 subsystem uses this header: TX status updates `link_sta_info.status_stats`, RX updates `ieee80211_sta_rx_stats`, power-save code uses `ps_tx_buf`, `tx_filtered`, and TIM helpers, TDLS uses TDLS flags and `tdls_chandef`, aggregation code uses `sta_ampdu_mlme`, and cfg80211 reporting uses `sta_set_sinfo()` declarations. Drivers see the embedded public `struct ieee80211_sta` while mac80211 recovers the private object with `container_of()`.

## Risks
The header encodes concurrency contracts that are easy to violate: aggregation arrays are RCU-protected with additional locking requirements, station lookups require RCU or the wiphy mutex, and many stats fields are intentionally single-path updated. `set_sta_flag()` warns if used for auth/assoc/authorized, but raw bit operations still exist in implementation code. MLO state has both private `link_sta_info` and public `ieee80211_link_sta` pointers that must remain aligned. Rate-stat bit packing must stay in sync with field widths and nl80211 rate metadata.

## Test/build signals
Build coverage is broad because this header is included by station, status, RX, TDLS, and KUnit code. Listed KUnit tests compile against `sta_info.h` in the MFP suite to set `WLAN_STA_MFP` and association bits. There is no standalone unit test for all structure invariants; most validation is compile-time, lockdep, WARNs, driver integration, and targeted tests in dependent modules.
