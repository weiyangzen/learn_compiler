# Research: sources/linux/net/mac80211/tdls.c

## Purpose
`tdls.c` implements Tunneled Direct Link Setup support for managed station interfaces. It builds TDLS management/data frames, manages setup/teardown operations, coordinates TDLS peer authorization with station state, recalculates channel and HT protection state, handles driver/user requests, and supports TDLS channel switching.

## Important APIs/data structures
- Public cfg80211/mac80211 entry points include `ieee80211_tdls_mgmt()`, `ieee80211_tdls_oper()`, `ieee80211_tdls_oper_request()`, `ieee80211_tdls_channel_switch()`, `ieee80211_tdls_cancel_channel_switch()`, `ieee80211_process_tdls_channel_switch()`, `ieee80211_teardown_tdls_peers()`, and `ieee80211_tdls_handle_disconnect()`.
- Work item `ieee80211_tdls_peer_del_work()` removes an unfinished setup peer after `TDLS_PEER_SETUP_TIMEOUT`.
- IE builders cover extended capabilities, supported channels, operating classes, BSS coexistence, link identifier, AID, WMM parameters, setup start/confirm IEs, teardown/discovery IEs, and channel-switch request/response IEs.
- Frame builders `ieee80211_prep_tdls_encap_data()`, `ieee80211_prep_tdls_direct()`, `ieee80211_tdls_build_mgmt_packet_data()`, and `ieee80211_tdls_prep_mgmt_packet()` allocate and populate SKBs.
- Channel-switch helpers build driver templates and parse incoming switch timing/link-id IEs into `ieee80211_tdls_ch_sw_params`.

## Control flow
Management requests first validate TDLS support, station interface type, and association. Setup requests enforce acceptable SMPS mode, only one concurrent peer setup, existing peer STA for success frames, queue flushing, peer tracking, and delayed cleanup. Packet preparation infers initiator state when old userspace omits it, builds either Ethernet-encapsulated TDLS data frames or direct public action responses, appends ordered IEs, sets AC priority, and transmits via the normal TX path.

Teardown stops queues, flushes direct traffic, sends teardown, clears `WLAN_STA_TDLS_PEER_AUTH`, and wakes queues. `ieee80211_tdls_oper()` enables a negotiated link by recalculating channel context/HT protection and setting peer auth, or disables it by killing pending TX, flushing queues, destroying the station, and recalculating context/protection. Channel-switch initiation validates peer capability, builds a channel-switch request template, invokes `drv_tdls_channel_switch()`, and marks the peer off-channel. Incoming switch requests/responses are parsed, validated for peer authorization and link-id initiator direction, converted to chandef/timing parameters, and passed to `drv_tdls_recv_channel_switch()`.

## Dependencies
This file depends on cfg80211 regulatory/channel helpers, `ieee80211_i.h`, `driver-ops.h`, rate/WME helpers, station lookup and TDLS flags from `sta_info.h`, supported-band capability builders, SKB helpers, wiphy work, and driver callbacks for TDLS discover protection, channel switching, cancellation, receive notifications, and SMPS recalculation.

## Integration points
Userspace reaches this file through cfg80211 TDLS management and operation callbacks. Station lifecycle code removes TDLS peers and cancels off-channel state during destruction. TX status code handles TDLS teardown retransmission via AP on failed direct ACK. Managed-mode state supplies BSSID, association, SMPS mode, queue control, and pending peer fields. Driver callbacks receive channel-switch templates and TDLS operation requests.

## Risks
TDLS setup is concurrency-sensitive because only one peer setup is tracked in `sdata->u.mgd.tdls_peer`, with delayed cleanup if authorization never completes. IE ordering with `extra_ies` relies on correct split tables; mistakes can generate non-compliant frames. Initiator inference preserves old userspace behavior but can be confusing during tests that send both request and response. Teardown resending depends on TX ACK status and careful SKB copying/ownership. Channel-switch parsing has regulatory checks but only supports practical 2/5 GHz inference and rejects untested frequency offsets. Link-id initiator validation must agree with `sta->sta.tdls_initiator`.

## Test/build signals
There are no direct TDLS KUnit tests in the listed files. Build coverage comes from mac80211. Runtime signals include cfg80211 TDLS setup/teardown/discovery tests, driver channel-switch callbacks, station flag transitions, TX status teardown retry behavior, and regulatory/channel validation logs.
