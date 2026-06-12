# Research: sources/linux/net/mac80211/ht.c

## Purpose

`ht.c` handles High Throughput (802.11n/HT) capability negotiation, HT capability overrides, block-ack session work, DELBA management, SMPS action handling, and HT channel-width notifications. It converts peer HT IEs into negotiated station state and coordinates aggregation/session state changes across station, TXQ, rate-control, and driver-facing APIs.

## Important APIs/Data Structures

- `ieee80211_apply_htcap_overrides()` applies user-configured HT capability masks for managed and IBSS interfaces.
- `ieee80211_ht_cap_ie_to_sta_ht_cap()` parses a peer HT capability IE, intersects it with local capability, updates station bandwidth/SMPS/aggregate limits, and returns whether station capability state changed.
- `ieee80211_sta_tear_down_BA_sessions()` stops RX and TX BA sessions for all TIDs.
- `ieee80211_ba_session_work()` processes deferred AMPDU start/stop/timer state for each TID.
- `ieee80211_send_delba()` and `ieee80211_process_delba()` send and process DELBA action frames.
- `ieee80211_send_smps_action()`, `ieee80211_request_smps()`, and `ieee80211_smps_mode_to_smps_mode()` handle SMPS control.
- `ieee80211_ht_handle_chanwidth_notif()` handles peer channel-width notification effects.
- Important state includes `struct ieee80211_sta_ht_cap`, `struct link_sta_info`, `struct sta_info`, `struct tid_ampdu_tx`, `struct txq_info`, and `struct ieee80211_if_managed`/`ieee80211_if_ibss` override fields.

## Control Flow

HT override application first selects the configured override/mask pair from either managed or IBSS interface state. It masks MCS RX bits, disables selected capabilities, enables allowed override bits such as 40 MHz intolerant and TX STBC, applies RX STBC bits, and constrains AMPDU factor/density.

Peer HT parsing starts from an empty negotiated `ht_cap`. If there is no peer IE or local HT support, it skips to applying empty state. Otherwise it optionally applies local overrides, masks symmetric capabilities to local support, handles asymmetric STBC bits, extracts AMPDU parameters, and computes the usable MCS RX mask based on local TX capability and peer RX capability. It updates max A-MSDU length, recalculates aggregates, stores the negotiated capability, determines current and maximum RX bandwidth from link channel width, and updates SMPS mode for AP/AP_VLAN/NAN peers.

BA teardown loops over all TIDs, stopping RX BA sessions first and TX BA sessions second. For destroy paths, it cancels pending AMPDU work and completes pending stop callbacks for live `tid_tx` objects.

`ieee80211_ba_session_work()` is a deferred worker over all TIDs. It handles expired RX reorder timers, requested RX stops, offloaded RX BA start/stop management, pending TX BA session activation from `tid_start_tx`, start callbacks, local stop requests, and stop callbacks. It respects `WLAN_STA_BLOCK_BA`; when fragmented TX is still pending, it stops the TXQ, waits with `synchronize_net()`, and requeues work.

DELBA send builds an action frame through `ieee80211_mgmt_ba()`, fills category/action/TID/initiator/reason, and transmits it. DELBA receive decodes initiator/TID and stops either the RX BA session or TX BA session. SMPS send builds an HT action frame, requests TX status, encodes link and SMPS mode in status data, and transmits on TID 7.

Channel-width notification updates `cur_max_bandwidth`, recalculates current bandwidth, notifies rate control, and reports station opmode changes through cfg80211 if the visible bandwidth changed.

## Dependencies

- Includes `ieee80211_i.h` for internal data structures and declarations.
- Includes `rate.h` for rate-control initialization/update APIs.
- Uses station and aggregation helpers declared in the same internal header, including `__ieee80211_stop_rx_ba_session()`, `__ieee80211_stop_tx_ba_session()`, `ieee80211_assign_tid_tx()`, and callback handlers.
- Uses SKB allocation/transmission helpers and management frame layout from mac80211/kernel headers.
- Requires wiphy locking for BA session work and some channel-width handling paths.

## Integration Points

- The HT parser is used by peer setup/update paths, including IBSS peer updates in `ibss.c`.
- IBSS capability overrides are populated during `ieee80211_ibss_join()` and consumed here.
- BA session work is embedded in station AMPDU MLME state and scheduled by aggregation start/stop paths outside this file.
- DELBA and SMPS management frames use `ieee80211_tx_skb()`/`ieee80211_tx_skb_tid()` and the BSSID selection helper in `ieee80211_i.h`.
- Rate-control and cfg80211 station opmode notifications observe bandwidth and supported-rate changes triggered here.

## Risks

- HT capability negotiation is sensitive to asymmetric TX/RX capability bits; incorrect masking can advertise unusable MCS or STBC combinations.
- `ieee80211_apply_htcap_overrides()` assumes only station and IBSS callers; other interface types warn and return.
- BA session worker interleaves spinlocks, TXQ flags, RCU-protected `tid_tx`, and work requeueing; races here can leak aggregation state or start sessions while blocked.
- The destroy path explicitly handles pending stop callbacks; missing it during hardware restart/reconfigure can leave `tid_tx` state inconsistent.
- SMPS action status data packs link and mode into limited bits; link ID and mode encoding must stay aligned with status handling code elsewhere.

## Test/Build Signals

- Build coverage should catch structure/prototype changes in station HT caps, AMPDU state, and management frame layouts.
- Capability tests should cover override masks, MCS intersection, STBC asymmetry, AMPDU factor/density limits, 20 MHz versus 40 MHz operation, and NAN/AP SMPS modes.
- Aggregation tests should exercise TID start, fragmented-TX delay/requeue, RX timeout stop, local stop, peer DELBA stop, and destroy teardown.
- Runtime debug output from HT/DELBA paths and cfg80211 opmode notifications are useful signals for integration testing.
