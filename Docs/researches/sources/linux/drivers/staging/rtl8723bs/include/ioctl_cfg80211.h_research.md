# Research: sources/linux/drivers/staging/rtl8723bs/include/ioctl_cfg80211.h

## Purpose
Declares the cfg80211 integration layer that bridges Realtek adapter state to Linux wireless device, scan, BSS, connection, management-frame, and regulatory-facing notifications.

## Important APIs/Data Structures
`struct rtw_wdev_priv` stores `wireless_dev`, owning `adapter`, active `cfg80211_scan_request`, scan-request lock, optional monitor netdev name, and flags for blocking and power management. APIs allocate/free/unregister wireless devices, initialize wiphy data, inform/unlink BSS entries, indicate scan completion, connection, disconnection, station association/disassociation, RX action frames, and query cfg80211 power management. Macros wrap cfg80211 calls such as `cfg80211_rx_mgmt`, `cfg80211_send_rx_assoc`, `cfg80211_mgmt_tx_status`, and remain-on-channel events.

## Control Flow
Driver MLME events flow into this layer after scans, joins, disconnects, and AP station changes. The layer turns internal `wlan_network` and management-frame data into cfg80211-visible objects and notifications. Scan completion clears or reports the outstanding scan request under the stored lock.

## Dependencies
Depends on Linux cfg80211 types (`wiphy`, `wireless_dev`, `cfg80211_bss`, `cfg80211_scan_request`) and driver types (`adapter`, `wlan_network`).

## Integration Points
Integrates `rtw_mlme.h` scan/join events, `rtw_mlme_ext.h` action-frame processing, AP station events from `rtw_ap.h`, and power-control state from `rtw_pwrctrl.h` with the kernel wireless stack.

## Risks
Notification ordering matters: cfg80211 must see scan completion, BSS information, association, and disconnection in consistent order. Scan-request locking is a concurrency risk. Wrapper macros hide kernel API signatures, so kernel-version drift can break builds.

## Test/Build Signals
Build against cfg80211 headers is the first signal. Runtime validation includes `iw scan`, connection/disconnection reporting, management-frame reception, AP station events, and no stale scan request warnings.
