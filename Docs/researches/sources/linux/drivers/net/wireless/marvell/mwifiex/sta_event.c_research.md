# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/sta_event.c

## Purpose

`sta_event.c` handles asynchronous firmware events for mwifiex station operation. It converts event IDs and event bodies into driver state changes, cfg80211 notifications, queued commands, power-save transitions, connection reset, TDLS updates, TX pause behavior, multi-channel status, coexistence tuning, block-ack maintenance, radar/channel reports, and firmware dump upload.

The file is the event-side counterpart to command construction and response handling. Events arrive from the bus layer as `MWIFIEX_TYPE_EVENT` packets, are decoded into `adapter->event_cause`, `adapter->event_body`, and `adapter->event_skb`, and are dispatched here by `mwifiex_process_sta_event()`.

## Important APIs and Data Structures

- `mwifiex_process_sta_event()` is the main event dispatcher. It switches on `adapter->event_cause` and handles `EVENT_*` firmware notifications.
- `mwifiex_reset_connect_state()` tears down station connection state after deauth/disassoc/link-lost events and reports disconnect to upper layers.
- `mwifiex_check_ibss_peer_capabilities()` parses IBSS peer management-frame TLVs to discover HT/VHT capabilities and max AMSDU size.
- `mwifiex_parse_tdls_event()` handles TDLS teardown and channel-switch events, updating station TDLS status and cfg80211.
- `mwifiex_process_tx_pause_event()`, `mwifiex_process_sta_tx_pause()`, and `mwifiex_process_uap_tx_pause()` parse TX pause TLVs and update port-open, station pause, and RA-list pause state.
- `mwifiex_process_multi_chan_event()` parses multi-channel TLVs, updates USB multi-channel status/ports, and triggers resync when needed.
- `mwifiex_bt_coex_wlan_param_update_event()` parses BT coexistence TLVs for aggregation window and scan timing changes.
- `mwifiex_fw_dump_info_event()` accumulates USB firmware dump event data and uploads the dump on end marker, timeout, or overflow.

The main event data sources are `adapter->event_cause`, `adapter->event_body`, and `adapter->event_skb`. The file updates `struct mwifiex_private`, `struct mwifiex_adapter`, `struct mwifiex_sta_node`, RA lists, TDLS status, block-ack tables, scan state, and power-save fields.

## Control Flow

Event processing enters `mwifiex_process_sta_event(priv)`. It reads the event ID from `adapter->event_cause`, keeps local pointers to the adapter and event body, and dispatches by `switch`.

Connection events (`EVENT_DEAUTHENTICATED`, `EVENT_DISASSOCIATED`, `EVENT_LINK_LOST`) check WPS/session and media state, extract a reason code from `adapter->event_body`, and call `mwifiex_reset_connect_state()` unless host MLME link-lost handling is enabled. `mwifiex_reset_connect_state()` clears media/auth/port state, disables TDLS links, cleans TX/RX queues, resets RSSI/NF/security/rate/HT state, preserves previous SSID/BSSID for reassociation, clears current BSS data, stops carrier/queues, reports disconnect, and updates related scan/association flags.

Power events update adapter power-save state. `EVENT_PS_SLEEP` sets `PS_STATE_PRE_SLEEP` and calls `mwifiex_check_ps_cond()`. `EVENT_PS_AWAKE` clears TX lock and wakeup retry state, handles PPS/UAPSD null-packet behavior, sets `PS_STATE_AWAKE` or `PS_STATE_SLEEP`, and deletes the wakeup timer. `EVENT_DEEP_SLEEP_AWAKE` calls `adapter->if_ops.wakeup_complete()` and clears `is_deep_sleep`. `EVENT_HS_ACT_REQ` sends the host-sleep config command.

Scan and signal events either notify cfg80211 or queue commands. Background scan report sends `HostCmd_CMD_802_11_BG_SCAN_QUERY`; background scan stopped calls `cfg80211_sched_scan_stopped()` and clears `sched_scanning`; extended scan report calls the ext-scan handler when allowed; RSSI threshold events notify cfg80211 CQM, request RSSI info, and set subscription state.

IBSS and 11n events manage peer state. IBSS station connect adds a station entry, parses HT/VHT capabilities when 11n is enabled, initializes aggregation priorities and RX sequence state. IBSS disconnect removes reorder/BA state, RA-list entries, and station entry. ADDBA, DELBA, BA timeout, and RXBA sync events call 11n helpers.

TDLS, TX pause, multi-channel, coexistence, channel report, radar, remain-on-channel expiration, channel switch announcement, and firmware dump events delegate to specialized helpers. Each helper parses TLVs or event bodies with bounds checks and applies focused state updates.

## Dependencies

This file depends on mwifiex internal headers `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, `wmm.h`, and `11n.h`. It uses firmware event IDs, TLV structures, private/adapter state, station list helpers, TDLS helpers, WMM/RA-list helpers, 11n block-ack helpers, scan helpers, and debug helpers.

It depends on Linux networking/cfg80211 APIs including netdev carrier/queue helpers, `cfg80211_michael_mic_failure()`, `cfg80211_cqm_rssi_notify()`, `cfg80211_sched_scan_stopped()`, `cfg80211_remain_on_channel_expired()`, and `cfg80211_tdls_oper_request()`.

It depends on kernel skb manipulation (`skb_pull()`, `skb_push()`), timers/workqueues, jiffies, memory allocation for firmware dump buffers, and endian helpers for TLV/event-body parsing.

## Integration Points

- Bus integration starts in files such as `sdio.c`, where event packets set `adapter->event_cause`, `adapter->event_body`, `adapter->event_received`, and `adapter->event_skb`.
- Command integration occurs when events trigger firmware commands, including host-sleep config, background scan query, WMM status query, RSSI info query, IBSS coalescing status, ADDBA response, deauthenticate on CSA, and other maintenance commands.
- cfg80211 integration reports disconnects, MIC failures, RSSI threshold crossings, scheduled scan stops/results, remain-on-channel expiration, and TDLS teardown.
- Data path integration occurs through TX/RX cleanup, netdev queue wake/stop, port-open changes, RA-list pause updates, BA stream/reorder table cleanup, and aggregation window updates.
- Power management integration occurs through adapter PS state, wakeup completion callback, wakeup timer, PPS/UAPSD state, host-sleep activation, and deep-sleep flags.
- Firmware dump integration occurs through adapter dump buffers and delayed dump upload work, currently gated to USB events in `mwifiex_fw_dump_info_event()`.

## Risks

- Event bodies are firmware-provided and variable length. Several helpers validate TLV lengths, but every pointer cast depends on `event_skb->len` and firmware ABI consistency.
- `mwifiex_check_ibss_peer_capabilities()` temporarily pulls and pushes skb data while parsing. Incorrect fixed offsets or malformed TLVs can skip capability discovery or read the wrong element stream.
- Connection reset touches many state fields and upper-layer notifications. Missing a field can leave stale security, TDLS, scan, rate, carrier, or queue state after disconnect.
- Power-save awake handling has nested conditions around PPS/UAPSD, null packets, data-sent state, port readiness, and wakeup timers. Small changes can cause stuck sleep/awake states or missed wakeups.
- TX pause and multi-channel events mutate per-peer and per-interface state based on TLVs. Invalid BSS identifiers, missing station entries, or role mismatches can produce partial state updates.
- Firmware dump event accumulation must remain bounded by `MWIFIEX_FW_DUMP_SIZE`; timeout and end-marker paths must avoid double upload or use-after-free of dump buffers.
- Some events intentionally only log. If firmware starts relying on host action for one of these events, the no-op behavior would be easy to miss.

## Test and Build Signals

- Build signals: event IDs, TLV structures, cfg80211 calls, TDLS helpers, 11n helpers, and WMM helpers must all resolve when building mwifiex.
- Disconnect signals: deauth, disassoc, and link-lost events should clear media state, stop carrier as appropriate, clean TX/RX, clear security flags, and notify cfg80211 exactly once.
- Power signals: sleep, awake, deep-sleep-awake, and host-sleep activation events should move adapter PS state and timers consistently; host interface `wakeup_complete` must be present for deep-sleep wake.
- Scan signals: background scan report should issue a query command; stopped events should clear scheduled scanning; extended scan reports should be ignored during abort/suspend cases but handled when interface is disabled as coded.
- TDLS/IBSS signals: peer connect/disconnect, ADDBA/DELBA, channel switch, and teardown events should update station entries, BA tables, RA lists, and cfg80211 requests correctly.
- TLV parser signals: malformed TX pause, multi-channel, coexistence, and channel/report TLVs should log and stop parsing without overrunning the skb.
- Firmware dump signals: USB firmware dump info events should allocate a dump buffer on first fragment, append bounded fragments, upload on end marker/overflow/timeout, and ignore non-USB dump info events.
