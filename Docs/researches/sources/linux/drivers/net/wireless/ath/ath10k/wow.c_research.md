# Research: sources/linux/drivers/net/wireless/ath/ath10k/wow.c

## Purpose

`wow.c` implements ath10k Wake-on-Wireless-LAN support for mac80211 power management. It advertises supported cfg80211 WoWLAN capabilities, translates cfg80211 wake settings into WMI wake events and patterns, configures firmware-side network-list offload for net-detect, transitions firmware and the host interface into suspend, and reverses that state on resume.

## Important APIs and data structures

The file's static `ath10k_wowlan_support` advertises disconnect and magic-packet support plus firmware pattern limits from `WOW_MIN_PATTERN_SIZE`, `WOW_MAX_PATTERN_SIZE`, and `WOW_MAX_PKT_OFFSET`. `ath10k_wow_init()` copies this into `ar->wow.wowlan_support`, adjusts pattern limits for native Wi-Fi decapsulation, conditionally adds `WIPHY_WOWLAN_NET_DETECT`, assigns `ar->hw->wiphy->wowlan`, and marks the device wakeup-capable.

The main mac80211-facing APIs are `ath10k_wow_op_suspend()`, `ath10k_wow_op_resume()`, and `ath10k_wow_op_set_wakeup()`. They are declared in `wow.h` and are expected to be wired into the driver's `ieee80211_ops` when PM support is enabled.

Internal helpers include `ath10k_wow_vif_cleanup()`, `ath10k_wow_cleanup()`, `ath10k_wow_convert_8023_to_80211()`, `ath10k_wmi_pno_check()`, `ath10k_vif_wow_set_wakeups()`, `ath10k_wow_set_wakeups()`, `ath10k_vif_wow_clean_nlo()`, `ath10k_wow_nlo_cleanup()`, `ath10k_wow_enable()`, and `ath10k_wow_wakeup()`. The code relies on `struct ath10k`, `struct ath10k_vif`, `struct cfg80211_wowlan`, `struct cfg80211_pkt_pattern`, `struct cfg80211_sched_scan_request`, and `struct wmi_pno_scan_req`.

## Control flow

Suspend starts in `ath10k_wow_op_suspend()`. The function locks `ar->conf_mutex`, verifies firmware WoWLAN support, clears existing wake events and patterns on all vdevs, configures requested wakeups, waits for pending TX completion, enables WoW in firmware, and then suspends the HIF layer. If HIF suspend fails after firmware WoW enable, it sends the firmware wakeup indication and cleans configured wakeups before returning failure to mac80211 as `1`.

Wakeup configuration is per virtual interface. `ath10k_vif_wow_set_wakeups()` builds a `wow_mask` based on vdev type and cfg80211 settings. IBSS/AP vdevs enable beacon, deauth/disassoc, WPS probe request, auth/assoc request, HTT, and RA-match events. STA vdevs enable disconnect-related events when requested, magic packet when requested, and PNO/NLO when `wowlan->nd_config` exists.

Pattern setup converts cfg80211's packed bitmask to a byte-per-byte mask expected by firmware. If the WMI RX decap mode is native Wi-Fi, Ethernet-format cfg80211 patterns are either converted from 802.3 to 802.11/RFC1042 headers or shifted by the native Wi-Fi header size delta. Each accepted pattern is sent with `ath10k_wmi_wow_add_pattern()`, and `WOW_PATTERN_MATCH_EVENT` is enabled.

PNO setup is validated and marshaled by `ath10k_wmi_pno_check()`. It checks match-set count, channel count, SSID lengths, copies SSIDs and channel frequencies, marks hidden networks based on scan SSIDs, derives fast/slow scan periods from one or two scan plans, copies random-MAC fields when requested, sets dwell times, and leaves a filled `struct wmi_pno_scan_req` for `ath10k_wmi_wow_config_pno()`.

Resume starts in `ath10k_wow_op_resume()`. It resumes HIF, sends `ath10k_wmi_wow_host_wakeup_ind()`, waits for `ar->wow.wakeup_completed`, then disables PNO if it had been enabled. On resume failures it moves an ON device to `ATH10K_STATE_RESTARTING`; other states are treated as unrecoverable for this path.

## Dependencies

The file includes `mac.h`, `<net/mac80211.h>`, `hif.h`, `core.h`, `debug.h`, `wmi.h`, and `wmi-ops.h`. It depends on mac80211/cfg80211 WoWLAN structures, device wakeup APIs, Linux completions, mutex/lockdep checks, list traversal over `ar->arvifs`, firmware feature bits, WMI service bits, and ath10k WMI operation wrappers.

It also depends on Ethernet and 802.11 header layouts through `struct ethhdr`, `struct ieee80211_hdr_3addr`, `struct rfc1042_hdr`, `ETH_HLEN`, `ETH_ALEN`, and `offsetof()` because the pattern conversion logic rewrites header offsets precisely.

## Integration points

The file integrates upward with mac80211 through suspend, resume, and set-wakeup ops and through `ar->hw->wiphy->wowlan` capability advertisement. It integrates downward with firmware through WMI helpers for add/delete pattern, add wake event, configure PNO, enable WoW, and host wakeup indication. It coordinates with HIF suspend/resume to stop the bus only after firmware has entered WoW.

State is shared through `ar->wow.max_num_patterns`, `ar->wow.wakeup_completed`, `ar->target_suspend`, `ar->nlo_enabled`, `ar->wmi.rx_decap_mode`, firmware feature maps, service maps, and `ar->state`. The cleanup paths are important integration points because stale firmware wake patterns or NLO state would affect later suspend cycles.

## Risks

The 802.3-to-802.11 pattern conversion is offset-sensitive. Incorrect handling of partial Ethernet headers, `pkt_offset`, or `pattern_len` could install wake patterns that never match or could overrun the fixed `WOW_MAX_PATTERN_SIZE` buffers. Native Wi-Fi mode reduces advertised pattern space because the inserted 802.11/RFC1042 header consumes bytes.

`ath10k_vif_wow_set_wakeups()` sets `ar->nlo_enabled = true` before PNO validation fully succeeds. If PNO validation fails, no NLO wake bit is enabled, but the resume cleanup path may still attempt to disable PNO. That is conservative but worth preserving deliberately.

Suspend/resume error handling is stateful. Firmware WoW enable, completion waits, HIF suspend, HIF resume, and host wakeup all have separate failure paths. Returning `1` instead of raw negative errors on suspend is intentional for mac80211's suspend contract, while resume may request restart or return `-EIO`.

## Test and build signals

Build coverage requires `CONFIG_PM`, because `wow.c` is only meaningful when PM support is compiled and `wow.h` exposes real prototypes. Compile-time signals include successful resolution of WMI WoW helpers, cfg80211 WoWLAN structures, and HIF suspend/resume APIs.

Runtime tests should cover suspend/resume with firmware advertising `ATH10K_FW_FEATURE_WOWLAN_SUPPORT` and `WMI_SERVICE_WOW`, magic-packet wake, disconnect wake, packet-pattern wake, and net-detect wake when `WMI_SERVICE_NLO` exists. Native Wi-Fi decap mode needs specific pattern tests because it exercises header conversion and the reduced pattern limits. Failure-path testing should verify cleanup when WMI pattern add, WoW enable, completion wait, or HIF suspend fails.
