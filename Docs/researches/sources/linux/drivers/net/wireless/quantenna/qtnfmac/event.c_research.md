# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/event.c

## Purpose
This file handles asynchronous QLINK firmware events. It dequeues event skbs from the transport queue, validates and dispatches them by MAC/VIF/event ID, and reports resulting state changes to cfg80211 and netdev layers.

## Important APIs/Data Structures
The single exported API is `qtnf_event_work_handler`. Internal handlers cover station association/deauth, BSS join/leave, management-frame RX, scan result and completion, frequency changes, radar/CAC events, external authentication, MIC failure, and OWE update. Important protocol structures include `qlink_event`, `qlink_event_sta_assoc`, `qlink_event_bss_join`, `qlink_event_scan_result`, `qlink_event_radar`, and related TLV forms. Kernel-facing outputs include `station_info`, `cfg80211_bss`, `cfg80211_chan_def`, `cfg80211_external_auth_params`, and `cfg80211_update_owe_info`.

## Control Flow
The transport layer queues event skbs and schedules `bus->event_work`. The worker dequeues each skb, validates minimum event size, resolves the target MAC with `qtnf_core_get_mac`, takes RTNL, and calls `qtnf_event_parse`. The parser bounds-checks VIF ID using `array_index_nospec`, selects the target VIF, and dispatches by QLINK event ID. Handlers validate payload length and interface mode, parse TLVs as needed, then call cfg80211 notification APIs and update carrier or station-list state.

## Dependencies
The file depends on `cfg80211.h`, `core.h`, `qlink.h`, `bus.h`, `trans.h`, `util.h`, `event.h`, and `qlink_util.h`. It uses cfg80211 notifications, Linux skb queues, RTNL locking, regulatory/channel conversion helpers, and qtnf station-list helpers.

## Integration Points
`core.c` initializes `bus->event_work` to this worker during attach. `trans.c` and bus receive paths feed control/event skbs into the transport queue. `commands.c` pairs with event handling for asynchronous operations such as scan, connect, external auth, CAC, and OWE. Netdev carrier state changes here affect normal data transmission.

## Risks
Malformed firmware events can cause incorrect cfg80211 notifications if length and TLV checks are incomplete. Interface-mode checks prevent AP events on station VIFs and vice versa. Several handlers depend on registered wiphy/netdev state and skip events during teardown. Event ordering matters: scan completion, join/leave, radar, and external auth can race with user-triggered interface cleanup.

## Test/Build Signals
This snapshot contains suspicious duplicated tokens in the external-auth handler (`{` repeated), which is a likely compile signal to inspect. Runtime tests should cover scan result/complete, successful and failed joins, missing-BSS join recovery, station assoc/deauth in AP mode, management RX, radar CAC state transitions, external SAE auth requests, MIC failures, and OWE update events. Malformed TLV tests are valuable because most handlers parse variable payloads.
