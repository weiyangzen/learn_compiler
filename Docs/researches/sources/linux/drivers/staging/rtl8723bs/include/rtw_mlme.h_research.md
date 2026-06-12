# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_mlme.h

## Purpose
Defines core MLME state for scanning, joining, roaming, link detection, WPS/P2P IE storage, AP capability accounting, timers, and MLME event/callback APIs.

## Important APIs/Data Structures
Key constants define BSS counts, join/scan timeouts, firmware state bits (`WIFI_ASOC_STATE`, `WIFI_SITE_MONITOR`, etc.), auth algorithms, scan types, and roam flags. Structures include `sitesurvey_ctrl`, `rt_link_detect_t`, `mlme_priv`, and `hostapd_priv`. APIs cover MLME initialization/free, event callbacks, timeout handlers, network queue management, join selection, auth/key setup, firmware-state inline helpers, scanned-network update, association resource cleanup, connect/disconnect/scan indications, IE restructuring, scan deny, HT IE handling, roaming, media status reporting, and security reset.

## Control Flow
Scan commands populate `scanned_queue`; survey events update network entries; join selection chooses a candidate; join callbacks update current network and firmware state; timers handle join/scan timeouts and dynamic checks; roaming can rescan/select candidates; indication APIs notify OS/cfg80211 layers.

## Dependencies
Uses `struct __queue`, `timer_list`, `qos_priv`, `ht_priv`, `wlan_network`, `wlan_bssid_ex`, `security_priv`, `xmit_frame`, and adapter/station types.

## Integration Points
Central state machine connecting command submission (`rtw_cmd.h`), event payloads (`rtw_event.h`), cfg80211 (`ioctl_cfg80211.h`), security (`rtw_security.h`), HT/QoS (`rtw_ht.h`, `rtw_qos.h`), AP mode, and HAL media-status reports.

## Risks
The header warns about lock ordering in `mlme_priv`; deadlocks are a known risk. Many pointers hold dynamically allocated IE buffers and must be freed consistently. State-bit transitions must remain atomic enough for timers, callbacks, and ioctl paths.

## Test/Build Signals
Runtime signals include scan timeout behavior, join success/failure, roaming, disconnect indications, WPS/P2P IE preservation, HT capability negotiation, and no MLME lock inversions under concurrent operations.
