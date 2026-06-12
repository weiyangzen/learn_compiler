# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/tdls.c

## Purpose
`tdls.c` implements Tunneled Direct Link Setup support for mwifiex station mode. It constructs and parses TDLS setup/confirm/teardown/discovery frames, manages per-peer TDLS state, moves queued packets during link setup, coordinates 11n/11ac capabilities, and maintains an automatic TDLS peer monitor.

## Important APIs/Data Structures
Public APIs include `mwifiex_send_tdls_data_frame`, `mwifiex_send_tdls_action_frame`, `mwifiex_process_tdls_action_frame`, `mwifiex_tdls_oper`, `mwifiex_get_tdls_link_status`, `mwifiex_get_tdls_list`, `mwifiex_disable_all_tdls_links`, `mwifiex_tdls_check_tx`, auto-TDLS list/timer helpers, and TDLS channel-switch config helpers. Important structures are `mwifiex_sta_node`, `mwifiex_auto_tdls_peer`, `mwifiex_ds_tdls_oper`, TDLS config structs, `ieee80211_tdls_data`, `ieee80211_mgmt`, HT/VHT capability and operation IEs, WMM IEs, and WMM RA lists.

## Control Flow
Setup creation adds or finds a peer entry, marks setup in progress, and moves matching queued packets into `priv->tdls_txq`. Frame construction allocates an skb with headroom, appends TDLS fixed fields, supported rates, HT/VHT capability/operation IEs, extended capability, WMM, and link ID, then queues it for TX. Incoming TDLS action frames are parsed into the peer's stored capability fields. Link enable validates peer state, sets 11n/11ac/WMM parameters, initializes BA permissions and RX sequence state, optionally enables channel-switch parameters, restores held packets, and updates auto-TDLS status. Disable/teardown cleans reorder/BA state, deletes peer entries, restores held packets through the AP path, and sends firmware TDLS operations.

## Dependencies
The file includes `main.h`, `wmm.h`, `11n.h`, `11n_rxreorder.h`, and `11ac.h`. It depends on WMM queue internals, station-list utilities, cfg80211 TDLS operation requests, firmware command submission, HT/VHT capability helpers, reorder cleanup, BA stream tables, timers, jiffies, and spinlocks.

## Integration Points
Station RX calls `mwifiex_process_tdls_action_frame` when TDLS Ethernet frames arrive. TX code marks TDLS packets through `MWIFIEX_BUF_FLAG_TDLS_PKT`. Utility functions block commands or data during TDLS channel switching based on station node status. Debug reporting asks `mwifiex_get_tdls_list`.

## Risks
The file mutates WMM RA queues while moving held/restored packets, so lock coverage and packet accounting are high risk. IE construction uses many fixed size estimates and `skb_put` calls, so length drift can overflow if estimates fall behind added IEs. Auto-TDLS timer and cfg80211 requests run asynchronously against peer state changes. The inspected source contains apparent duplicate statements in several areas, which should be treated as a build and review signal.

## Test/Build Signals
Validation should cover TDLS setup, response, confirm, teardown, discovery request/response, link enable/disable firmware operations, auto-TDLS RSSI-triggered setup and teardown, channel-switch start/stop/config, and 11n/11ac peers with BA/reorder cleanup. Kernel build warnings/errors are important because the file is large and visibly contains duplicated fragments in the snapshot.
