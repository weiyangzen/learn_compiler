# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/mlo.c

## Purpose
This file implements MLO/EMLSR policy for the iwlwifi MLD path. It decides when Enhanced Multi-Link Single Radio mode is blocked, unblocked, exited, retried, or entered through link selection, and it reacts to firmware notifications, Bluetooth coexistence, channel-load changes, NAN activity, non-BSS links, and throughput counters.

## Important APIs/Data Structures
- `iwl_mld_block_emlsr()`, `iwl_mld_block_emlsr_sync()`, `iwl_mld_unblock_emlsr()`, and `iwl_mld_exit_emlsr()` are the external block/unblock/exit entry points.
- `iwl_mld_select_links()` scans active interfaces and chooses active links based on grades, RSSI, channel load, band compatibility, and EMLSR eligibility.
- `iwl_mld_emlsr_pair_state()` is KUnit-visible and returns an EMLSR exit-reason mask for a candidate primary/secondary link pair.
- `struct iwl_mld_link_sel_data` carries link id, chandef, signal, and grade for link-pair evaluation.
- Per-VIF state under `mld_vif->emlsr` stores blockers, selected links, primary link, delayed works, exit history, throughput counters, and prevention timing state.

## Control Flow
Blocking sets a reason bit, logs the aggregate blocker mask, optionally cancels throughput checks for the TPT blocker, and exits EMLSR to a retained link. Unblocking clears the reason bit, reschedules throughput checks when appropriate, and triggers an internal MLO scan once all blockers are gone. Exiting EMLSR reduces active links with `ieee80211_set_active_links*()`, records exit-prevention state, and clears averaged channel-load data that is invalid while EMLSR is active.

Link selection collects usable links seen in the most recent MLO scan, defaults to the single best graded link, then tries every pair when EMLSR is enabled and unblocked. Pair validation rejects low RSSI, CSA, 2.4 GHz with active BT, most equal-band pairs, and insufficient channel load. Firmware mode and transition-failure notifications either request EMLSR exit, force connection loss on invalid firmware references, or return to the firmware-designated surviving link after failed entry.

## Dependencies
The file depends on mac80211 active-link APIs, wiphy delayed work, channel contexts, `iwl_mld_phy` channel-load state, scan timestamps, link/station private data, and firmware notification structs from the MLD stack. It calls helpers such as `iwl_mld_int_mlo_scan()`, `iwl_mld_get_link_grade()`, `iwl_mld_get_chan_load()`, `iwl_mld_get_chan_load_by_others()`, and link dereference helpers defined elsewhere.

## Integration Points
`mlo.h` exposes these helpers to NAN, ROC, notification, link-management, coexistence, and data-path modules. NAN and ROC use the blocker API while active. Notification dispatch calls the EMLSR mode and transition-failure handlers. PHY channel-load updates call `iwl_mld_emlsr_check_chan_load()`, and BT coexistence updates call `iwl_mld_emlsr_check_bt()`.

## Risks
The logic is timing-sensitive: delayed unblocks, prevention windows, throughput counting, and scan freshness all affect active-link state. Several paths require wiphy locking and protected link dereferences; missing those would corrupt EMLSR state. The code assumes at most two active EMLSR links and warns if firmware/mac80211 capabilities grow beyond that. Bad firmware link ids can trigger disconnects to keep driver and firmware state coherent.

## Test/Build Signals
`iwl_mld_emlsr_pair_state()` is exported for KUnit when enabled, giving direct coverage for pair-validation policy. Build-time signals include `WARN_ON*`, `BUILD_BUG_ON`-style assumptions in related headers, and compiler checking through the enum switch helpers that intentionally omit `default`.
