# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_mlme.c

## Purpose

`rtw_mlme.c` implements the core MLME state machine for RTL8723BS. It manages scan result storage, join/roam candidate selection, association and disassociation events, station/AP/IBSS state transitions, security reset, HT/WMM IE restructuring, timers, scan-deny handling, dynamic checks, and OS/cfg80211 notifications.

## Important APIs and Data Structures

- `rtw_init_mlme_priv` initializes `struct mlme_priv`, scan/free queues, default station mode, roaming thresholds, and MLME timers.
- Scan-network management APIs include `rtw_alloc_network`, `_rtw_free_network`, `_rtw_find_network`, `rtw_free_network_queue`, `rtw_update_scanned_network`, `rtw_add_network`, and `rtw_get_oldest_wlan_network`.
- State and event APIs include `rtw_survey_event_callback`, `rtw_surveydone_event_callback`, `rtw_joinbss_event_prehandle`, `rtw_joinbss_event_callback`, `rtw_stassoc_event_callback`, `rtw_stadel_event_callback`, `rtw_indicate_connect`, and `rtw_indicate_disconnect`.
- Candidate selection APIs include `rtw_select_and_join_from_scanned_queue`, `rtw_select_roaming_candidate`, `rtw_roaming`, and `_rtw_roaming`.
- Security/key APIs include `rtw_reset_securitypriv`, `rtw_set_auth`, `rtw_set_key`, and `rtw_restruct_sec_ie`.
- WMM/HT APIs include `rtw_restruct_wmm_ie`, `rtw_ht_use_default_setting`, `rtw_build_wmm_ie_ht`, `rtw_restructure_ht_ie`, `rtw_update_ht_cap`, `rtw_issue_addbareq_cmd`, and `rtw_append_exented_cap`.
- Timers include association timeout, scan timeout, dynamic check, and scan-deny clear timers.

## Control Flow

Initialization allocates a fixed pool of `MAX_BSS_CNT` `wlan_network` records, links them into `free_bss_pool`, initializes `scanned_queue`, sets station-mode defaults, configures roaming policy, clears scan deny, and sets up timers. Cleanup frees association/probe IE buffers and the network pool.

Scan results arrive through `rtw_survey_event_callback`, which validates result size, updates IBSS timestamps when needed, and, when not currently linking, adds or updates the result in the scanned queue. `rtw_update_scanned_network` matches by BSSID/SSID/capability, reuses the oldest entry when the pool is exhausted, preserves stronger probe-response information over beacon information, and smooths signal strength/RSSI with `update_network`.

Scan completion runs through `rtw_surveydone_event_callback`. It clears WPS probe request data, clears `_FW_UNDER_SURVEY`, restarts signal-stat timing, then either continues a deferred join, creates an IBSS when needed, handles roaming scan failures/retries, or performs active-roam candidate checks. It finally schedules transmit, reports cfg80211 survey completion, and indicates scan done.

Join success is prehandled by `rtw_joinbss_event_prehandle`, which validates firmware join result and BSS size, handles special security-reset failures, locates the target scan entry, updates `cur_network`, updates station info for station mode, indicates connect, and cancels the association timer. `rtw_joinbss_event_callback` then forwards the join result to MLME extension and schedules transmit.

Disconnect/station-delete events run through `rtw_stadel_event_callback`. Station mode decides whether the event should trigger roaming based on reason and roam flags, frees association resources, indicates disconnect, removes the old scan entry, and calls `_rtw_roaming`. IBSS mode frees the station and may recreate an IBSS when the last peer leaves.

Timeout paths are timer-driven. `_rtw_join_timeout_handler` retries roaming joins while attempts remain, otherwise indicates disconnect and clears scan state. `rtw_scan_timeout_handler` clears scan state and reports an aborted scan. The dynamic timer either runs reduced watchdog logic while in firmware power-save mode or enqueues the full dynamic check command, then may trigger auto scan/roam scanning.

Security and association IE construction is split across helpers. `rtw_restruct_sec_ie` copies fixed IEs, appends WPS or supplicant WPA/RSN IE, and appends PMKID when cached. `rtw_restruct_wmm_ie`, `rtw_build_wmm_ie_ht`, and `rtw_restructure_ht_ie` add WMM and HT capability/operation IEs for join requests. `rtw_update_ht_cap` reads negotiated HT state after association and configures AMPDU, channel offset, MCS, SM power save, and protection state.

## Dependencies

- Includes `linux/etherdevice.h`, `drv_types.h`, `hal_btcoex.h`, and `linux/jiffies.h`.
- Uses command-layer APIs from `rtw_cmd.c` for scan, join, create-BSS, disconnect, key setting, security reset, dynamic checks, BA requests, and LPS control.
- Uses IEEE 802.11 helpers from `rtw_ieee80211.c` for IE parsing, beacon capability, WPS detection, supported rates, and IE construction.
- Integrates with station management, transmit/receive, HAL register/configuration hooks, AP mode, cfg80211 notifications, power-control helpers, and Bluetooth coexistence.
- Uses kernel timers, spinlocks, atomics, linked lists, `jiffies`, and network carrier APIs.

## Integration Points

- `rtw_ioctl_set.c` initiates joins, scans, mode changes, and disconnections that this file executes as MLME state transitions.
- `rtw_cmd.c` calls MLME functions when command callbacks or driver-extra work complete.
- MLME extension firmware events call the event callbacks here to update host-side state.
- cfg80211 integration is visible in connect, disconnect, IBSS connect, scan done, BSS unlink, and station association indications.
- HAL and power-management integration controls media status reports, ODM station info, RX aggregation thresholds, HT/AMPDU settings, LPS/IPS denial windows, and dynamic watchdog behavior.

## Risks

- Locking is intricate: some functions require `pmlmepriv->lock`, some also take `scanned_queue.lock`, and callbacks may release/reacquire locks around timer deletion. Lock order mistakes can deadlock or race scan/join state.
- Scan queue entries move between `scanned_queue` and `free_bss_pool`; stale `cur_network_scanned`, `roam_network`, or fixed entries can cause use-after-free-like logical errors if not cleared consistently.
- Several IE restructuring paths manually index IE lengths and fixed offsets; malformed or unusually long supplicant/AP IEs can expose off-by-one or buffer-size assumptions.
- `rtw_reset_securitypriv` clears most of `security_priv` while preserving selected PMKID/TKIP state, so adding fields to `security_priv` may require explicit preservation or reinitialization.
- Roaming decisions depend on RSSI differences, scan freshness, and current scanned entry presence; missing `cur_network_scanned` disables roaming and warns.
- Dynamic scan and power-save logic can suppress scans during busy traffic or while linked, affecting connection latency and roam responsiveness.
- HT negotiation intentionally limits some capabilities such as one-stream MCS mask and conditional 40 MHz operation; changes can affect interoperability.

## Test and Build Signals

- Build coverage should catch timer callback prototypes, structure field changes, and helper prototype drift across command, HAL, station, cfg80211, and IE code.
- Scan tests should verify queue insertion/update/reuse, hidden SSID handling, signal smoothing, scan timeout, and scan-done indication.
- Join tests should cover successful infrastructure association, firmware join failure, association timeout, WPS join, WPA/WPA2 PMKID append, and IBSS master creation.
- Disconnect/roam tests should exercise expiration-triggered roam, active roam, no-candidate failure, station-delete events, and scan-entry cleanup.
- AP/IBSS tests should cover station associate/delete callbacks, media status reports, broadcast/multicast station handling, and IBSS recreation after the last peer leaves.
- HT/WMM tests should verify generated join IEs, negotiated channel width/offset, AMPDU enablement, BA request issuance, and max-rate behavior under legacy, WEP/TKIP, and AES links.
