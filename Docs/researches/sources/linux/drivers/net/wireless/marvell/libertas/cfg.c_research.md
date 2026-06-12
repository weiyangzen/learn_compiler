# Research: sources/linux/drivers/net/wireless/marvell/libertas/cfg.c

## Purpose
This file is the Libertas cfg80211 implementation. It exposes scan, connect, disconnect, key management, station stats, interface mode changes, IBSS join/leave, power management, wiphy allocation/registration, and regulatory callbacks for Marvell Libertas firmware.

## Important APIs/Data Structures
The main exported APIs are `lbs_cfg_alloc()`, `lbs_cfg_register()`, `lbs_cfg_free()`, `lbs_scan_done()`, `lbs_scan_deinit()`, `lbs_disconnect()`, `lbs_send_disconnect_notification()`, and `lbs_send_mic_failureevent()`. The central operation table is `lbs_cfg80211_ops`. Static data defines 2.4 GHz channels, 802.11b/g rates, supported cipher suites, scan dwell times, and TLV size limits.

## Control Flow
Scanning builds a command with SSID, channel-list, rates, and optional WPS TLVs, scanning channels in groups of `LBS_SCAN_BEFORE_NAP` and rescheduling work between groups. Scan responses are parsed into BSS descriptors and reported with `cfg80211_inform_bss()`. Connect optionally triggers an internal scan, finds a matching BSS, configures WEP/WPA/RSN state, sets auth/radio, sends an associate command, and reports `cfg80211_connect_result()`. IBSS flow either joins an existing BSS or starts a new one, then fabricates enough IE data to inform cfg80211.

## Dependencies
The file depends on cfg80211, 802.11 IE parsing, unaligned access helpers, Libertas firmware command helpers from `cmd.h`, shared declarations in `decl.h`, and mesh hooks from `mesh.h`.

## Integration Points
It translates cfg80211 operations into firmware commands via `lbs_cmd_with_response()`, `lbs_set_channel()`, `lbs_set_radio()`, `lbs_set_mac_control()`, `lbs_set_11d_domain_info()`, and power-save helpers. `cmdresp.c` calls its notification functions for disconnect and MIC failure events. Main initialization calls `lbs_cfg_register()` after firmware capabilities are known.

## Risks
TLV construction uses fixed maximum buffer estimates; any new IE/TLV growth must preserve bounds. Scan and connect share `priv->scan_req`, delayed work, and wait queues, so cancellation/teardown ordering is important. Older firmware maps association status codes differently. Key deletion is effectively a no-op, relying on connect-time cleanup.

## Test/Build Signals
Signals include wiphy registration with expected interface modes, successful active/passive scans, connect/disconnect with WEP/TKIP/CCMP/open networks, MIC failure notification, IBSS join/start/leave, regulatory country updates calling 11d commands, and power management rejection when firmware or polling mode cannot support it.
