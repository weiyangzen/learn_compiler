# Research: sources/linux/drivers/staging/rtl8723bs/include/sta_info.h

## Purpose
Defines station table, per-station state, ACLs, RSSI/statistics, association/auth lists, sleeping-station tracking, and station allocation/lookup APIs.

## Important APIs/Data Structures
Constants define `IBSS_START_MAC_ID`, `NUM_STA`, and `NUM_ACL`. Structures include `rtw_wlan_acl_node`, `wlan_acl_pool`, `rssi_sta`, `stainfo_stats`, `sta_info`, and `sta_priv`. `sta_info` stores locks, list/hash links, adapter, per-station TX/RX privates, sleep queue, state/AID/MACID, security keys and PNs, rates/RSSI, RA mask, HT state, BA/reorder controls, AP auth/assoc fields, WPA/WMM/UAPSD fields, association request copy, ODM signal fields, and management sequence tracking. APIs initialize/free station private state, compute offset, lookup by offset/MAC, allocate/free stations, initialize/get broadcast-multicast station, and enforce ACL access.

## Control Flow
Station allocation pulls from `free_sta_queue`, hashes by MAC, initializes TX/RX/reorder/security state, then AP/MLME code moves stations through auth/assoc lists. Traffic updates stats and sleeping queues; disconnect/free returns station entries and clears AID/MACID mappings.

## Dependencies
Depends on `sta_xmit_priv` from `rtw_xmit.h`, `sta_recv_priv` and `recv_reorder_ctrl` from `rtw_recv.h`, `ht_priv` from `rtw_ht.h`, security `Keytype`/`pn48`, queues, timers, and list/spinlock primitives.

## Integration Points
Central to AP mode, MLME join state, TX classification, RX reorder/security, rate adaptation, HAL MACID/CAM programming, and ACL enforcement.

## Risks
`NUM_STA` is 32, so allocation exhaustion is possible. Station lifetime interacts with timers, queues, CAM IDs, MACIDs, and sleeping frames. Security material lives in station state and must be cleared on free. Hash/list locking must be consistent.

## Test/Build Signals
Runtime signals include station association/disassociation, ACL behavior, no station leaks after AP stop/disconnect, correct per-station stats, and stable BA/reorder operation.
