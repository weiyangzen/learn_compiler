# Research: sources/linux/net/wireless/wext-sme.c

## Purpose

`wext-sme.c` provides cfg80211 managed-mode Station Management Entity compatibility for Wireless Extensions. It maps legacy frequency, ESSID, AP, generic IE, and MLME ioctls into cfg80211 connection and disconnection operations.

## Important APIs/Data Structures

- `cfg80211_mgd_wext_connect()` builds a `cfg80211_connect_params` request from `wdev->wext` cached settings.
- `cfg80211_mgd_wext_siwfreq()`/`giwfreq()` set or report the requested/current channel.
- `cfg80211_mgd_wext_siwessid()`/`giwessid()` set or report SSID state.
- `cfg80211_mgd_wext_siwap()`/`giwap()` set or report fixed BSSID/AP state.
- `cfg80211_wext_siwgenie()` stores association IEs.
- `cfg80211_wext_siwmlme()` maps deauth/disassoc commands to `cfg80211_disconnect()`.

## Control Flow

Setter ioctls validate that the interface is a station, update the relevant cached WEXT connection field, disconnect an existing connection when the requested parameter changes, and call `cfg80211_mgd_wext_connect()` when enough information is present. The connect helper copies WEXT IEs, default key state, privacy state, optional cached keys, previous BSSID, and SSID into a cfg80211 connect request. Getter ioctls prefer current BSS state, reject unsupported multi-link state where needed, and otherwise return cached WEXT values.

## Dependencies

The file depends on cfg80211 registered devices, `struct wireless_dev`, wiphy locking, nl80211 interface types and channels, Ethernet address helpers, association IE storage, cached key structures, and cfg80211 connect/disconnect APIs.

## Integration Points

It is used by cfg80211's WEXT handler table for station interfaces. `wext-core.c` routes legacy ioctls to these handlers when `wiphy->wext` is active. It bridges old `iwconfig` workflows into cfg80211's normal connection machinery.

## Risks

WEXT has limited expressiveness for modern Wi-Fi. Multi-link operation returns `-EOPNOTSUPP` or `-EINVAL` in several getters. Connection retries are implicit through cached SSID/channel/BSSID state, and disconnect event suppression depends on whether another immediate connect is expected. Generic IE updates disconnect but do not automatically reconnect.

## Test/Build Signals

Build requires cfg80211 WEXT compatibility. Runtime signals include station-only validation warnings, correct connect/disconnect behavior after `SIOCSIWFREQ`, `SIOCSIWESSID`, and `SIOCSIWAP`, MLME deauth/disassoc handling, and failures on unsupported MLO/current-link cases.
