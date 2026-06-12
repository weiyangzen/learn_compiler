# Research: sources/linux/net/wireless/ibss.c

## Purpose
Implements cfg80211 IBSS/ad-hoc join, leave, joined-event handling, state cleanup, and legacy Wireless Extensions compatibility for IBSS configuration.

## Important APIs/Data Structures
Key functions are `__cfg80211_join_ibss()`, `cfg80211_leave_ibss()`, `cfg80211_clear_ibss()`, `cfg80211_ibss_joined()`, and `__cfg80211_ibss_joined()`. With `CONFIG_CFG80211_WEXT`, it also provides WEXT set/get handlers for frequency, ESSID, and AP/BSSID. Important state lives in `wdev->u.ibss`, `wdev->connect_keys`, WEXT IBSS fields, and `struct cfg80211_cached_keys`.

## Control Flow
Join rejects active CAC, duplicate joins, and invalid cached keys, fills default basic rates when not supplied, installs WEP key pointers from cached keys, stores the chandef, and calls `rdev_join_ibss()`. On successful driver join, it records SSID state. Driver notification through `cfg80211_ibss_joined()` queues an event; processing resolves the BSS, updates held/current BSS references, uploads connect keys, sends nl80211 notification, and optionally WEXT AP events. Leave calls `rdev_leave_ibss()`, clears owner/state, removes keys, releases current BSS, clears QoS map, and schedules DFS update.

## Dependencies
Depends on cfg80211 BSS lookup/reference helpers, nl80211 notifications, WEXT helpers when enabled, driver wrappers from `rdev-ops.h`, and channel helpers from `chan.c`.

## Integration Points
Called from `core.c` leave and netdevice-up paths, and from nl80211/WEXT configuration paths. BSS reference state integrates with scan/BSS caches and SME key upload.

## Risks
Reference pairing for `current_bss` is critical. Default basic-rate selection differs for 2.4 GHz versus 5/6 GHz. WEXT paths may leave and rejoin IBSS when frequency, SSID, or BSSID changes. Active CAC blocks joining to avoid conflicting radar detection.

## Test/Build Signals
Builds into `cfg80211.o`, with extra coverage under `CONFIG_CFG80211_WEXT`. Tests should cover join/leave, driver joined event, missing BSS warning paths, WEP cached keys, WEXT auto-channel selection, invalid channels, BSSID validation, and DFS update after leave.
