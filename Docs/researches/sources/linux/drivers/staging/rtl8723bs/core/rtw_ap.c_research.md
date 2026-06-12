# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_ap.c

## Purpose
Implements AP-mode management for the RTL8723BS driver: BSS startup, beacon parsing/updating, station lifetime management, ACLs, AP security key commands, and AP state restore/teardown.

## Important APIs/Data Structures
Uses `struct adapter`, `mlme_priv`, `mlme_ext_priv`, `sta_priv`, `sta_info`, `security_priv`, `wlan_bssid_ex`, `ht_priv`, and ACL structures. Key entry points include `init_mlme_ap_info()`, `rtw_check_beacon_data()`, `start_bss_network()`, `update_beacon()`, `expire_timeout_chk()`, `ap_free_sta()`, `rtw_sta_flush()`, `rtw_ap_restore_network()`, `start_ap_mode()`, and `stop_ap_mode()`.

## Control Flow
AP mode initialization resets beacon/ACL/station counters. Beacon data from hostapd-like userspace is validated and parsed for SSID, channel, rates, ERP, WPA/WPA2, WMM, and HT IEs, then starts BSS setup through command flow. `start_bss_network()` programs AP mode, BSSID, EDCA, security, beacon interval, channel/bandwidth, rates, capabilities, beacon contents, and broadcast/multicast station state. Station updates configure HT/QoS/rate state and hardware ODM/RA entries. Periodic expiration removes unauthenticated or inactive stations, optionally probing with null data. Join/leave paths update ERP/HT protection counters and beacon IEs. Stop flushes stations, clears ACL/security/IE state, reinitializes broadcast state, and notifies BT coexistence.

## Dependencies
Depends on Realtek MLME, command, HAL, cfg80211 indication, security, station-management, xmit, beacon, HT/WMM/WPA parsing, and Bluetooth coexistence helpers.

## Integration Points
Called by cfg80211/AP control paths, MLME timers, command completion paths, and station association/disassociation handling. Hardware programming is delegated to `rtw_hal_*`, `set_channel_bwmode()`, CAM/key commands, and beacon commands.

## Risks
Beacon IE rewriting uses manual offsets and fixed `MAX_IE_SZ` bounds; mistakes can corrupt beacon state. Many functions assume AP state and valid station list membership. Station removal mixes list locking with callbacks that can have side effects. HT operation update appears inverted by returning early when HT is enabled, which is a behavior risk. Security/key setup uses asynchronous command allocation paths that can fail.

## Test/Build Signals
AP mode should start with valid beacon data, advertise expected WPA/WPA2/WMM/HT IEs, accept and expire stations, update TIM/ERP/HT beacons, install group/pairwise keys, restore after power transitions, and issue cfg80211 station disassociation notifications on removal.
