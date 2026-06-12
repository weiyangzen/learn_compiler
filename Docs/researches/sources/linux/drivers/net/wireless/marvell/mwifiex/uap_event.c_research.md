# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/uap_event.c

## Purpose
`uap_event.c` handles firmware events specific to AP/uAP interfaces. It reports station association and deauthentication to cfg80211, updates local station and capability state, reacts to BSS active/idle/start events, and delegates 11n, scan, power-save, and TX-status events to shared handlers.

## Important APIs/Data Structures
The primary API is `mwifiex_process_uap_event`. Internal helper `mwifiex_check_uap_capabilities` parses BSS-start TLVs. Important structures include `mwifiex_private`, `mwifiex_adapter`, `mwifiex_assoc_event`, `station_info`, `mwifiex_sta_node`, `host_cmd_ds_11n_batimeout`, WMM parameter IEs, and firmware event bodies/skbs.

## Control Flow
On station association, the handler extracts association request IEs when present, reports `cfg80211_new_sta`, adds a local station entry, and initializes HT/AMPDU capability state if AP 11n is enabled. On station deauth, it reports `cfg80211_del_sta`, removes reorder/BA/WMM state, and deletes the station entry. BSS idle clears media/port state and TX/RX queues; BSS active opens the port; BSS start sets the netdev address from the event, resets histogram data, and parses HT/VHT/WMM capabilities. Shared events handle AMSDU aggregation limits, ADDBA/DELBA/BA timeout, extended scan reports, TX status, and power-save sleep/awake transitions.

## Dependencies
The file includes `decl.h`, `main.h`, and `11n.h`. It depends on cfg80211 station notifications, WMM setup, 11n reorder/BA helpers, common TX cleanup, station-list utilities, scan event handling, TX status parsing in `txrx.c`, and power-save helpers.

## Integration Points
The generic event dispatcher routes AP-role firmware events here. uAP TX/RX depends on `media_connected`, `port_open`, AP HT/VHT flags, WMM setup, and station list entries maintained by this handler. cfg80211 userspace visibility of associated stations comes through these callbacks.

## Risks
Association event parsing relies on firmware event layout and length-derived IE offsets. Capability parsing temporarily pulls the skb to skip fixed BSS-start data, then pushes it back; misuse would corrupt event skb state. Station add can fail after cfg80211 has already been notified, leaving a reporting/state mismatch.

## Test/Build Signals
Relevant validation includes AP station association/reassociation/deauth, HT and non-HT clients, BSS start/idle/active transitions, WMM parameter parsing, ADDBA/DELBA events, BA timeout, TX status reports, extended scan reports, and power-save sleep/awake events.
