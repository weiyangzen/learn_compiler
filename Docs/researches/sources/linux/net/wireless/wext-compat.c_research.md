# Research: sources/linux/net/wireless/wext-compat.c

## Purpose

`wext-compat.c` implements cfg80211 compatibility handlers for legacy Linux Wireless Extensions ioctls. It translates WEXT requests such as mode, frequency, range, RTS/fragmentation/retry thresholds, encryption keys, authentication, power management, bitrate, AP/ESSID, PMKSA, and wireless statistics into cfg80211 state and rdev driver operations.

The file exists as a compatibility bridge while cfg80211/nl80211 is the native wireless control API. It exposes `cfg80211_wext_handler`, a `struct iw_handler_def` installed by cfg80211-enabled wireless interfaces when `CONFIG_CFG80211_WEXT` is enabled.

## Important APIs/Data Structures

- Public or externally referenced handlers:
  - `cfg80211_wext_giwname()`, `cfg80211_wext_siwmode()`, `cfg80211_wext_giwmode()`, `cfg80211_wext_giwrange()`.
  - `cfg80211_wext_freq()` parses `struct iw_freq` into MHz or auto.
  - `cfg80211_wext_siwrts()`, `cfg80211_wext_giwrts()`, `cfg80211_wext_siwfrag()`, `cfg80211_wext_giwfrag()`, `cfg80211_wext_giwretry()`.
  - `cfg80211_wext_handler` maps WEXT ioctl numbers to handlers and supplies wireless statistics.
- Private handlers:
  - Encryption: `cfg80211_set_encryption()`, `cfg80211_wext_siwencode()`, `cfg80211_wext_siwencodeext()`, `cfg80211_wext_giwencode()`.
  - Frequency/AP/ESSID dispatchers: `cfg80211_wext_siwfreq()`, `cfg80211_wext_giwfreq()`, `cfg80211_wext_siwap()`, `cfg80211_wext_giwap()`, `cfg80211_wext_siwessid()`, `cfg80211_wext_giwessid()`.
  - TX power, auth, power save, bitrate, stats, and PMKSA handlers.
- Key structures:
  - `struct wireless_dev` holds current iftype, wiphy, WEXT compatibility state, connection state, power-save state, and link/client state.
  - `struct cfg80211_registered_device` exposes `rdev->ops` and the embedded `wiphy`.
  - WEXT request containers include `union iwreq_data`, `struct iw_point`, `struct iw_param`, `struct iw_freq`, `struct iw_encode_ext`, `struct iw_range`, and `struct iw_statistics`.
  - cfg80211 translation targets include `struct key_params`, `struct cfg80211_bitrate_mask`, `struct cfg80211_chan_def`, `struct cfg80211_pmksa`, and `struct station_info`.

## Control Flow

Simple getters/setters translate directly between WEXT fields and cfg80211 state. Name always returns `IEEE 802.11`. Mode setting maps WEXT modes to `NL80211_IFTYPE_STATION`, `ADHOC`, or `MONITOR`, locks the wiphy, and calls `cfg80211_change_iface()` if the type changed. Mode getting maps cfg80211 iftypes back to WEXT modes.

Range reporting zeroes an `iw_range`, fills WEXT version, retry/RTS/fragmentation bounds, signal quality conventions based on `wiphy->signal_type`, encryption capabilities from advertised cipher suites, enabled frequencies from supported bands, event capability bits, and ESSID scan capability.

Frequency setters are interface-type dispatchers. Station and IBSS requests are delegated to managed/IBSS WEXT SME helpers. Monitor and mesh parse `iw_freq`, resolve a channel, validate or build a 20 MHz channel definition, and call monitor or mesh channel setters. Frequency getters similarly delegate station/IBSS and query monitor channel through `rdev_get_channel()`.

Threshold handlers mutate wiphy state under the wiphy mutex, call `rdev_set_wiphy_params()`, and restore old values on driver failure. RTS supports disabled/auto or fixed nonnegative values. Fragmentation enforces a minimum of 256 and even length. Retry enforces limit semantics and updates short, long, or both retry counts.

Encryption handling is the most complex path. `cfg80211_wext_siwencode()` handles legacy WEP key ioctls, while `cfg80211_wext_siwencodeext()` handles WEP/TKIP/CCMP/AES-CMAC extended keys. Both normalize key index, cipher, key data, peer address, sequence, remove/default-TX flags, and call `cfg80211_set_encryption()`. That helper allocates persistent WEXT key storage as needed, rejects MLO links and unsupported iftypes, validates key settings, adds/deletes keys through rdev operations when connected, stores pre-connection WEP keys, manages default data and management keys, and may leave/rejoin IBSS so privacy bit changes take effect.

Authentication setters update the WEXT connection profile for station mode. They translate WPA version bits, group and pairwise ciphers, AKM suites, privacy flag, and authentication algorithm into cfg80211 connection crypto fields. Several legacy WEXT auth knobs are accepted as no-ops.

TX power maps WEXT dBm requests to cfg80211 automatic, limited, fixed, or rfkill-disabled states. Power management maps WEXT power mode and timeout to `rdev_set_power_mgmt()`. Bitrate setting builds a legacy-rate mask across all supported bands for a fixed rate or maximum rate and calls `rdev_set_bitrate_mask()`; bitrate getting reads station TX bitrate with `rdev_get_station()` and formats it through `cfg80211_calculate_bitrate()`.

Wireless statistics are produced only for station interfaces with `get_station` support. The handler obtains the current BSSID, queries station info, converts signal fields to WEXT quality/level semantics, maps dropped/failed counters, releases station-info dynamic content, and returns a static `iw_statistics` buffer guarded by RTNL assumptions.

AP, ESSID, and PMKSA handlers dispatch by iftype or PMKSA command. AP/ESSID station paths use managed-mode WEXT helpers; IBSS paths use IBSS WEXT helpers. PMKSA add/remove/flush maps directly to rdev PMKSA operations.

At the end, `cfg80211_handlers[]` maps standard WEXT ioctls to these functions and `cfg80211_wext_handler` exposes the table plus stats callback.

## Dependencies

- WEXT and wireless headers: `<linux/wireless.h>`, `<net/iw_handler.h>`, and `<net/cfg80211-wext.h>`.
- cfg80211/nl80211 headers and local internals: `<net/cfg80211.h>`, `<linux/nl80211.h>`, `"wext-compat.h"`, `"core.h"`, and `"rdev-ops.h"`.
- Netdevice, ARP, Ethernet, allocation, rfkill, station-info, key, channel, and bitrate helpers.
- Managed/IBSS WEXT SME helpers declared in `wext-compat.h` and implemented in the companion WEXT SME code.

## Integration Points

- `cfg80211-$(CONFIG_CFG80211_WEXT)` builds this file with `wext-sme.o`.
- cfg80211 interfaces use `cfg80211_wext_handler` as the WEXT ioctl handler definition.
- Driver interaction occurs through rdev operation wrappers: interface change, wiphy params, key add/delete/default, monitor/mesh channel, TX power, power management, bitrate mask, station query, and PMKSA operations.
- Connection profile updates feed managed-mode WEXT SME paths rather than initiating all connection work in this file.
- `cfg80211_validate_key_settings()` and `cfg80211_calculate_bitrate()` come from `util.c`, making WEXT behavior share native cfg80211 validation and rate formatting.

## Risks

- This compatibility layer must preserve legacy WEXT behavior, including permissive key deletion and pre-connection WEP key storage, while still enforcing cfg80211 security rules.
- WEXT has weaker or different semantics than nl80211. Translation gaps can produce surprising behavior around automatic frequency, auth flags, no-op auth settings, TX power limits, and quality metrics.
- MLO links are rejected in key and bitrate paths; future compatibility expectations may differ for multi-link devices.
- Encryption and IBSS rejoin logic can disrupt active connections if default key/privacy transitions are mishandled.
- Static wireless statistics depend on RTNL serialization. Reusing that pattern outside the expected call path would be unsafe.
- Several handlers assume `dev->ieee80211_ptr` exists and belongs to cfg80211; misuse on non-wireless netdevs would fail or dereference invalid state.

## Test/Build Signals

- Build coverage requires `CONFIG_CFG80211_WEXT`; the Makefile includes `wext-compat.o wext-sme.o` only for that option.
- Useful ioctl-level tests include `SIOCGIWNAME`, mode set/get, range query, frequency set/get for station/IBSS/monitor/mesh, RTS/frag/retry set/get, WEP and extended key set/delete, auth settings, TX power/rfkill behavior, power save, bitrate set/get, AP/ESSID dispatch, and PMKSA add/remove/flush.
- Driver-operation failure paths should be tested for rollback of RTS, fragmentation, retry, and default-key state.
- Runtime signals include `-EOPNOTSUPP`, `-EINVAL`, `-ENOLINK`, `-ENOENT`, and `-ENOMEM` returns from unsupported iftypes, invalid WEXT encodings, missing driver ops, disconnected management-key setup, absent keys, and allocation failures.
