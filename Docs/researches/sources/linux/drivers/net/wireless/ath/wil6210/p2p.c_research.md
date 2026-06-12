# Research: sources/linux/drivers/net/wireless/ath/wil6210/p2p.c

## Purpose

`p2p.c` implements Wi-Fi Direct discovery support for wil6210. It handles P2P listen/search operations, social-channel scan detection, discovery timers, delayed listen scheduling, listen cancellation, and cleanup of radio operations.

## Important APIs and Data Structures

- Constants define the P2P wildcard SSID, DMG social channel, search duration, and default beacon interval.
- `wil_p2p_is_social_scan()` detects scan requests targeting the P2P social channel and wildcard SSID.
- `wil_p2p_search()` starts active discovery/search behavior.
- `wil_p2p_listen()` starts remain-on-channel/listen behavior for a wireless device.
- `wil_p2p_stop_discovery()` stops firmware discovery state and returns the previous discovery state.
- `wil_p2p_cancel_listen()` cancels listen by cookie.
- Work/timer callbacks `wil_p2p_listen_expired()`, `wil_p2p_search_expired()`, and `wil_p2p_delayed_listen_work()` transition discovery state and notify cfg80211.
- `wil_p2p_stop_radio_operations()` cancels all pending P2P radio work.

## Control Flow

Search and listen paths validate current state, program firmware discovery/listen commands through WMI, update `vif->p2p` state, and arm timers or work. Expiration callbacks clear state, notify cfg80211 remain-on-channel completion where appropriate, and may schedule delayed listen after search. Cancellation checks the listen cookie, stops discovery in firmware, cancels delayed work/timers, and emits completion notification.

## Dependencies

The file depends on cfg80211 scan and remain-on-channel APIs, WMI P2P/discovery commands, VIF state in `struct wil6210_vif`, timers, workqueues, and driver mutex conventions around VIF/radio operations.

## Integration Points

cfg80211 operation implementations call these helpers for scan/listen/cancel flows. `main.c` and `netdev.c` call stop/deinit paths during down, reset, and VIF teardown. `debugfs.c` and station state indirectly reflect the results of P2P role and discovery transitions.

## Risks

P2P state is asynchronous and uses timers/work, so cancellation and reset must avoid double notification or stale cookies. Search/listen transitions can conflict with active scans or other VIF operations. Firmware discovery commands can fail after local state has started changing, so error paths must leave cfg80211-visible state consistent.

## Test and Build Signals

Build signals include cfg80211 remain-on-channel APIs and WMI command declarations. Runtime tests should cover social scan detection, listen start/expire/cancel, delayed listen after search, reset while discovery is active, and no cfg80211 warnings for duplicate or missing remain-on-channel completion.
