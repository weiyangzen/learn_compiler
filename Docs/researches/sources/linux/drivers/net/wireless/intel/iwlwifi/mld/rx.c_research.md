# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/rx.c

## Purpose

This file implements MLD receive-path processing for MPDUs, monitor-mode PHY notifications, radiotap metadata construction, duplicate and PN validation, crypto status handling, reorder handoff, and RX queue synchronization. It is the main bridge from firmware RX descriptors to mac80211 `ieee80211_rx_napi()`.

## Important APIs/Data Structures

- `struct iwl_mld_rx_phy_data` caches PHY notification or MPDU descriptor fields: rate flags, GP2 timestamp, signal energy, PHY info, first-subframe state, and whether a data frame exists.
- `iwl_mld_rx_mpdu()` is the primary MPDU receive function.
- `iwl_mld_pass_packet_to_mac80211()` validates PN on RSS queues and calls `ieee80211_rx_napi()`.
- `iwl_mld_is_dup()` performs per-queue duplicate detection and A-MSDU subframe PN allowance.
- `iwl_mld_sync_rx_queues()` sends an internal RX queue sync command and waits for all queues.
- `iwl_mld_handle_rx_queues_sync_notif()` consumes RX queue sync notifications and dispatches internal payloads such as DELBA.
- `iwl_mld_handle_phy_air_sniffer_notif()` pairs monitor PHY metadata with later MPDUs or emits no-PSDU radiotap frames.

## Control Flow

MPDU flow validates packet and MPDU descriptor lengths, extracts PHY data, allocates an skb, initializes band/frequency, looks up the station/link under RCU, performs duplicate detection and BA timestamp updates, marks monitor A-MPDU state, handles CRC/overrun status, fills TSF/boottime fields, builds rate/signal/radiotap status, handles crypto and protected management beacons, builds the skb payload from descriptor memory and RX page fragments, captures time-sync frames, passes through reorder handling, and finally calls mac80211 or drops/free the skb.

Radiotap flow converts firmware rate flags and optional air-sniffer notifications into legacy, VHT, HE, EHT, EHT-USIG, L-SIG, vendor, and no-PSDU metadata. Monitor-mode PHY notifications are cached for the next data MPDU when PLCP succeeded and the PPDU has data; otherwise they generate a synthetic no-PSDU skb.

RX queue sync flow sends `TRIGGER_RX_QUEUES_NOTIF_CMD` with an internal aligned payload and a cookie, sets a bitmask for all RX queues, waits up to one second, and clears queue bits as matching notifications arrive.

## Dependencies

The file depends on mac80211 RX status/radiotap APIs, SKB/page-fragment helpers, station/link private data, aggregation/reorder code, time sync, firmware RX descriptor bit definitions, PTP adjustment for monitor timestamps, checksum helpers, cfg80211 protected-management reporting, and KUnit static stubs.

## Integration Points

`notif.c` calls `iwl_mld_rx_mpdu()` for MPDUs, `iwl_mld_handle_rx_queues_sync_notif()` for RX queue sync, and `iwl_mld_handle_phy_air_sniffer_notif()` for monitor PHY notifications. Aggregation code consumes DELBA sync payloads and reorder decisions. Station code provides duplicate/PN/replay state and MPDU counters used by MLO throughput policy.

## Risks

This path is performance- and correctness-sensitive. PN validation is skipped on queue 0 and delegated to mac80211 for multicast/non-data/fragment complexity, but RSS queues require driver-side per-key/per-TID tracking. Duplicate detection must handle A-MSDU subframe indexes correctly or it can drop valid subframes or allow replays. Radiotap construction appends data to the skb before the 802.11 frame, so field ordering and available headroom matter. RX queue sync uses a one-second timeout and cookie matching; stale notifications are rejected. Monitor PHY metadata can become stale if no matching MPDU arrives, so the next PHY notification releases an error/no-data frame.

## Test/Build Signals

KUnit exports/stubs exist for `iwl_mld_pass_packet_to_mac80211()` and `iwl_mld_is_dup()`. Build coverage validates many `BUILD_BUG_ON()` bit mappings between firmware fields and radiotap/mac80211 constants. Runtime logs include invalid descriptor sizes, duplicate drops, MIC/ICV failures, invalid rates, RX queue sync timeout/duplicate response, and air-sniffer notification size checks. Tests should cover PN replay, duplicate/A-MSDU handling, crypto status flags, RX queue sync cookie mismatch, no-PSDU monitor frames, and EHT/HE radiotap mapping.
