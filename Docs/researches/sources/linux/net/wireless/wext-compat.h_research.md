# Research: sources/linux/net/wireless/wext-compat.h

## Purpose

`wext-compat.h` is the internal header that connects cfg80211's generic WEXT compatibility handlers with the managed-mode and IBSS-specific WEXT SME helpers. It declares the legacy Wireless Extensions entry points that are shared across `wext-compat.c` and companion WEXT SME implementation files.

The header keeps the generic WEXT handler table independent from station/IBSS connection details while still allowing frequency, AP, and ESSID operations to be dispatched by interface type.

## Important APIs/Data Structures

- IBSS WEXT helper declarations:
  - `cfg80211_ibss_wext_siwfreq()` and `cfg80211_ibss_wext_giwfreq()`.
  - `cfg80211_ibss_wext_siwap()` and `cfg80211_ibss_wext_giwap()`.
  - `cfg80211_ibss_wext_siwessid()` and `cfg80211_ibss_wext_giwessid()`.
- Managed station WEXT helper declarations:
  - `cfg80211_mgd_wext_siwfreq()` and `cfg80211_mgd_wext_giwfreq()`.
  - `cfg80211_mgd_wext_siwap()` and `cfg80211_mgd_wext_giwap()`.
  - `cfg80211_mgd_wext_siwessid()` and `cfg80211_mgd_wext_giwessid()`.
- Generic WEXT helper declarations:
  - `cfg80211_wext_siwmlme()` for MLME commands.
  - `cfg80211_wext_siwgenie()` for generic IE data.
  - `cfg80211_wext_freq()` for parsing WEXT frequency encoding.
  - `cfg80211_wext_handler`, the exported `struct iw_handler_def` used by cfg80211 netdevices.
- Request data types are WEXT-oriented: `struct net_device`, `struct iw_request_info`, `struct iw_freq`, `struct sockaddr`, `struct iw_point`, `union iwreq_data`, and `struct iw_handler_def`.

## Control Flow

This header does not implement runtime control flow. Its declarations define the call graph used by `wext-compat.c`: generic WEXT ioctl handlers inspect the current `wireless_dev` iftype and dispatch station-mode operations to `cfg80211_mgd_wext_*()` or IBSS operations to `cfg80211_ibss_wext_*()`. Shared helpers such as MLME, generic IE, and frequency parsing are callable from the generic layer and the SME-specific layer.

The include guard `__WEXT_COMPAT` prevents repeated declaration conflicts. The header includes WEXT handler definitions before declaring functions so each prototype has the ioctl request types available.

## Dependencies

- Includes `<net/iw_handler.h>` for WEXT handler types and ioctl request structures.
- Includes `<linux/wireless.h>` for Wireless Extensions constants and data structures.
- Depends on cfg80211 and netdevice types being available through included headers or forward declarations provided by those headers.
- The declared functions are implemented across `wext-compat.c` and the companion WEXT SME source that is built with WEXT compatibility.

## Integration Points

- `wext-compat.c` includes this header to call managed and IBSS WEXT helpers and to expose `cfg80211_wext_handler`.
- The companion WEXT SME implementation includes this header to provide matching definitions for the declared station/IBSS operations.
- The wireless Makefile builds `wext-compat.o` together with `wext-sme.o` under `CONFIG_CFG80211_WEXT`, so this header is the local contract between those objects.
- Netdevice WEXT hookup uses the declared `cfg80211_wext_handler` as the handler table for cfg80211-backed wireless devices.

## Risks

- Prototype drift between this header and implementations will break builds or, worse, cause ioctl argument interpretation bugs if signatures are changed inconsistently.
- The header exposes only station and IBSS frequency/AP/ESSID helpers; new interface-specific WEXT behavior must either extend this contract or remain handled in the generic dispatcher.
- Because WEXT request structures are legacy and loosely typed, keeping the exact parameter types matters for handler table compatibility.
- Include guard naming is broad and lacks a trailing `_H`; collisions are unlikely inside the kernel tree but still possible in theory.

## Test/Build Signals

- `CONFIG_CFG80211_WEXT=y` or module builds should compile both `wext-compat.c` and the companion WEXT SME file against this header.
- Link-time validation confirms that all declared station/IBSS helpers, `cfg80211_wext_siwmlme()`, `cfg80211_wext_siwgenie()`, `cfg80211_wext_freq()`, and `cfg80211_wext_handler` have exactly one compatible definition.
- Functional signals come from WEXT ioctl tests for station and IBSS frequency, AP, ESSID, MLME, and generic IE operations, since those paths cross this header boundary.
