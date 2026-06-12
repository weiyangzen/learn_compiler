# Research: sources/linux/net/mac80211/agg-rx.c

## Purpose
`agg-rx.c` implements receive-side A-MPDU Block Ack session management for mac80211. It accepts or rejects peer ADDBA requests, creates reorder-buffer state when mac80211 handles reordering, notifies drivers through `ampdu_action`, sends ADDBA responses and DELBA frames, and tears down RX aggregation sessions from timers, driver requests, peer requests, or station cleanup.

## Important APIs/Data Structures
- `__ieee80211_start_rx_ba_session()` validates and starts an RX BA session for one station/TID.
- `__ieee80211_stop_rx_ba_session()` stops an RX BA session and frees `struct tid_ampdu_rx` state through RCU.
- `ieee80211_process_addba_request()` parses an incoming ADDBA request and delegates to the start helper.
- `ieee80211_stop_rx_ba_session()`, `ieee80211_manage_rx_ba_offl()`, and `ieee80211_rx_ba_timer_expired()` are driver-facing exported helpers that mark work bits and queue station aggregation work.
- `struct tid_ampdu_rx` stores reorder queues, timers, timeout, sequence numbers, buffer size, and state flags.
- `ieee80211_add_addbaext()` and `ieee80211_retrieve_addba_ext_data()` handle ADDBA extension element data for HE/EHT/MLO/S1G-sized reorder buffers.

## Control Flow
Incoming ADDBA requests are parsed for dialog token, timeout, start sequence number, BA policy, TID, and buffer size. Extension-element parsing may expand the buffer size for HE/EHT/MLO stations. The start helper validates TID range, S1G NDP BlockAck requirements, station capabilities, suspend/block state, BA policy, maximum buffer size, duplicate dialog tokens, and existing sessions.

If the driver advertises hardware reorder-buffer support, mac80211 only calls `drv_ampdu_action(... RX_START ...)` and records success. Otherwise it allocates `tid_ampdu_rx`, initializes reorder queues and timers, asks the driver to start RX aggregation, and publishes the state through RCU. Successful starts set the station's valid aggregation bit and optionally send an ADDBA response. Stop flow clears the RCU pointer and valid bit, notifies the driver with `RX_STOP`, optionally sends DELBA, cancels timers, marks the reorder state removed, and frees buffers after an RCU grace period.

## Dependencies
- Core 802.11 definitions from `<linux/ieee80211.h>` and `<net/mac80211.h>`.
- Local station, interface, parser, and driver-operation helpers through `ieee80211_i.h` and `driver-ops.h`.
- Timer, RCU, spinlock, SKB queue, and wiphy workqueue primitives.
- Driver `ampdu_action` callbacks are required to actually start or stop device-side RX aggregation.

## Integration Points
- Consumed by management RX paths that call `ieee80211_process_addba_request()`.
- Shares station aggregation state with `sta_info` and the aggregation work item.
- Interacts with reorder release logic through `ieee80211_release_reorder_timeout()`.
- Sends management/action frames through `ieee80211_tx_skb()`.
- Exports driver helpers for offloaded RX BA management and timer notification.

## Risks
- TID state is split across bitmaps, RCU pointers, timers, and driver callbacks; ordering mistakes can lead to stale reorder timers or use-after-free.
- Buffer size negotiation varies across HT, HE, EHT, valid-links MLO, and S1G; accepting an unsupported size can overflow driver or reorder assumptions.
- The delayed BA policy check is capability-sensitive and easy to regress for mixed legacy/S1G cases.
- Hardware reorder-buffer support means `tid_rx` can be absent even when the session is valid; callers must handle both modes.
- ADDBA extension parsing accepts optional data from peer frames and must tolerate malformed or missing elements.

## Test/Build Signals
- Build signals include successful compilation against `struct tid_ampdu_rx`, station MLME fields, and driver `ampdu_action` definitions.
- Runtime smoke tests should include successful ADDBA negotiation, duplicate ADDBA handling, DELBA teardown, session timeout, reorder timeout, and driver-triggered BA stop.
- Feature coverage should include software reorder buffers, hardware reorder-buffer offload, HE/EHT extended buffer sizes, and S1G NDP BlockAck behavior.
