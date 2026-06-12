# Research: sources/linux/drivers/net/wireless/ath/ath12k/wow.c

## Purpose
`wow.c` implements ath12k Wake-on-Wireless-LAN support. It translates cfg80211/mac80211 WoWLAN requests into firmware WMI wake events, packet patterns, PNO net-detect scans, ARP/NS and GTK offloads, keepalives, hardware filtering, and HIF suspend/resume sequencing.

## Important APIs/Data Structures
- `ath12k_wow_init()` publishes `struct wiphy_wowlan_support` capabilities to wiphy and marks the device wakeup-capable.
- `ath12k_wow_op_suspend()`, `ath12k_wow_op_resume()`, and `ath12k_wow_op_set_wakeup()` are mac80211-facing PM entry points exported from this file.
- `ath12k_wow_enable()` and `ath12k_wow_wakeup()` issue firmware sleep/wake commands and wait on completions.
- `ath12k_wow_vif_set_wakeups()` maps `struct cfg80211_wowlan` requests to `enum wmi_wow_wakeup_event` bits and WMI pattern commands.
- `ath12k_wow_convert_8023_to_80211()` rewrites cfg80211 Ethernet packet patterns into native Wi-Fi offsets and masks when rx decap mode is `ATH12K_HW_TXRX_NATIVE_WIFI`.
- `ath12k_wow_pno_check_and_convert()`, `ath12k_wow_arp_ns_offload()`, `ath12k_gtk_rekey_offload()`, and `ath12k_wow_set_keepalive()` prepare firmware offloads used while the host sleeps.

## Control Flow
Suspend first clears existing wake events and patterns, then programs requested wakeups for default-link non-P2P vdevs. It enables protocol offloads, waits for TX completion, applies a hardware data filter for STA vdevs, enables null-frame keepalive, and finally asks firmware to enter WoW. After successful firmware suspend, host interrupts are disabled and HIF is suspended. Resume reverses the sequence: HIF resumes, IRQs are re-enabled, firmware is woken, NLO and hardware filters are cleaned, protocol offloads are disabled, and keepalive is disabled. Error paths attempt cleanup or firmware wakeup before returning mac80211-style recovery status.

## Dependencies
- Includes Linux delay, IPv6, inet-device, mac80211, and ath12k headers `mac.h`, `core.h`, `hif.h`, `debug.h`, `wmi.h`, and `wow.h`.
- Depends on WMI helpers for WoW enable/wakeup, wake events, pattern add/delete, PNO config, hardware data filter, ARP/NS offload, GTK rekey, and keepalive.
- Depends on mac80211/cfg80211 structures such as `struct ieee80211_hw`, `struct cfg80211_wowlan`, `struct cfg80211_pkt_pattern`, and scheduled scan requests.
- Uses wiphy locking expectations via `lockdep_assert_wiphy()`.

## Integration Points
- mac80211 PM callbacks call the exported suspend/resume/set_wakeup functions.
- Firmware completions arrive through ath12k core/WMI/HTC paths using `ab->htc_suspend` and `ab->wow.wakeup_completed`.
- Network-stack IPv6/ARP state is read from the vif netdev to configure NS and ARP offloads.
- Vdev state from `ath12k_link_vif` and `ath12k_vif` determines whether wake events apply to STA, AP, IBSS, or P2P roles.

## Risks
- Pattern conversion is offset-sensitive; native Wi-Fi decap mode reduces advertised pattern length/offset capacity and any miscalculation can create missed wake patterns.
- Suspend error handling returns `1` for many failures to trigger mac80211 recovery behavior, so callers need to interpret nonzero results carefully.
- PNO conversion validates counts and SSID lengths but logs invalid scan-plan counts without immediately failing in that branch.
- ARP/NS offload snapshots live interface addresses under IPv6 locks; stale or unsupported-scope addresses can reduce wake coverage.
- WoW enable retries are bounded by firmware completion timing, so firmware NACKs or missing HTC completion lead to suspend timeout.

## Test/Build Signals
- Build requires `CONFIG_PM` to compile these PM operations.
- Useful runtime tests include magic packet wake, pattern wake in Ethernet and native Wi-Fi decap modes, disconnect wake, AP/IBSS wake events, net-detect/PNO wake, GTK rekey failure handling, and IPv4/IPv6 offload wake behavior.
- Suspend/resume logs for WMI command failures, HTC suspend timeout, HIF suspend/resume failure, and cleanup failures are primary diagnostic signals.
