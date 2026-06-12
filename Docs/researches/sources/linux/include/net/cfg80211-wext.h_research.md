# Research: sources/linux/include/net/cfg80211-wext.h

## Purpose

This header declares temporary Wireless Extensions handlers backed by cfg80211. It supports drivers that have not fully converted away from wext while still routing operations through cfg80211-compatible implementations.

## Important APIs/data structures

- `cfg80211_wext_giwname()` reports the wireless protocol/name.
- `cfg80211_wext_siwmode()` and `cfg80211_wext_giwmode()` set/get interface mode.
- `cfg80211_wext_siwscan()` and `cfg80211_wext_giwscan()` start and retrieve scans.
- `cfg80211_wext_giwrange()` reports supported wireless extension ranges.
- `cfg80211_wext_siwrts()`/`cfg80211_wext_giwrts()` set/get RTS threshold.
- `cfg80211_wext_siwfrag()`/`cfg80211_wext_giwfrag()` set/get fragmentation threshold.
- `cfg80211_wext_giwretry()` reads retry settings.
- All handlers share the wext signature using `struct net_device`, `struct iw_request_info`, `union iwreq_data`, and `extra`.

## Control flow

Legacy wext dispatch tables call these functions when userspace issues wireless extension ioctls. The handler decodes the `iwreq_data` payload, operates on the `net_device` through cfg80211 state, and writes results or scan data into `wrqu`/`extra`. Setters mutate configuration, while getters report current state or capabilities.

## Dependencies

The header includes netdevice, wireless extension definitions, and iw_handler definitions. It depends on cfg80211 implementation code elsewhere to provide the declared functions.

## Integration points

Wireless drivers that still expose wext handlers can install these functions in their iw_handler tables. The functions bridge old ioctl userspace to cfg80211-managed device configuration, scan, and capability state.

## Risks

This is explicitly temporary compatibility surface, so semantics can differ from native cfg80211/nl80211 paths. Handlers must validate `extra` buffer sizes and wext payload formats carefully, especially scan result formatting. Drivers using these declarations may carry legacy mode/threshold behavior that does not map cleanly to modern cfg80211 capabilities.

## Test/build signals

Build tests should compile drivers that include the temporary wext handler declarations. Runtime tests should cover wext name, mode set/get, scan trigger/result retrieval, range reporting, RTS/fragmentation threshold handling, and retry queries through wireless extension ioctls.
