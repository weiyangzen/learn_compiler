# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/scan.c

## Purpose

`scan.c` implements scan configuration, scan request construction, scan start/stop, and scan notification handling for Intel iwlwifi MVM. It supports regular scans, scheduled scans, net-detect scans, LMAC and UMAC firmware APIs, multiple UMAC command versions, adaptive dwell, fragmented scans, EBS, 6 GHz colocated and passive scan behavior, P2P GO coexistence, MEI/CSME limited scan filtering, and ACS channel survey collection.

## Important APIs/Data Structures

- Public entry points include `iwl_mvm_config_scan()`, `iwl_mvm_reg_scan_start()`, `iwl_mvm_sched_scan_start()`, `iwl_mvm_scan_stop()`, `iwl_mvm_scan_size()`, `iwl_mvm_report_scan_aborted()`, and notification handlers for LMAC/UMAC completion, iteration completion, match-found, and channel survey events.
- `struct iwl_mvm_scan_params` is the central per-request aggregate. It holds scan type, high-band scan type, channels, SSIDs, flags, random MAC data, probe request buffer, match sets, scan plans, 6 GHz colocated data, passive-6 GHz state, P2P-GO-respect state, TSF-report link ID, and BSSID.
- `scan_timing[]` maps `enum iwl_mvm_scan_type` to suspend and max-out-of-channel timing values.
- UMAC command generation is versioned through `struct iwl_scan_umac_handler` and handlers for versions 12, 14, 15, 16, and 17, with a fallback legacy UMAC builder.
- `scan_channel_segments[]`, `p2p_go_friendly_chs[]`, and `social_chs[]` encode channel-index and adaptive-dwell override policy.
- Scan status is tracked with `mvm->scan_status`, `mvm->scan_uid_status[]`, `mvm->max_scans`, `mvm->scan_vif`, `mvm->scan_link_id`, `mvm->scan_start`, and delayed timeout work.

## Control Flow

Scan type selection begins with `_iwl_mvm_get_scan_type()`. It counts active non-P2P interfaces, detects DCM with P2P GO, considers traffic load and low-latency state, and chooses unassociated, wild, mild, fragmented, or fast-balance scan types. CDB devices compute low-band and high-band scan types separately with `iwl_mvm_get_scan_type_band()`.

Probe requests are assembled by `iwl_mvm_build_scan_probe()`. The helper optionally randomizes the source address in software, builds a probe-request header, adds an empty SSID placeholder, copies per-band IEs, injects a DS parameter set element when RRM support needs it, copies common IEs, and adds a WFA TPC report IE unless firmware supports inserting it.

`iwl_mvm_reg_scan_start()` delegates to `_iwl_mvm_single_scan_start()`. That function requires the MVM mutex, rejects scans before LAR regulatory setup, resolves running-scan conflicts, validates command size limits, fills `iwl_mvm_scan_params` from `cfg80211_scan_request`, selects scan types and P2P-respect flags, builds the probe request, optionally enables passive 6 GHz scanning, builds the firmware command, pauses TCM, sends the command, records the UID/status, and schedules a regular-scan timeout.

`iwl_mvm_sched_scan_start()` follows the same broad pattern for `cfg80211_sched_scan_request`, but also configures scheduled-scan profiles, sets pass-all versus match filtering, handles scan plans and start delay, strips non-PSC 6 GHz channels from scheduled scans when needed, and updates scheduled-scan pass-all state on failure.

Command construction branches in `iwl_mvm_build_scan_cmd()`. Without UMAC scan capability, it emits `SCAN_OFFLOAD_REQUEST_CMD` through `iwl_mvm_scan_lmac()`. With UMAC capability, it allocates a free UID, selects the exact `SCAN_REQ_UMAC` command version, and calls the matching builder. Older builders fill flat command layouts and tails; version 12+ builders split general, periodic, probe, and channel parameters. Version 14+ handles modern 6 GHz colocated scan data, and version 17 stores the band in channel flags plus PSD data.

Channel parameter filling handles several policies. Generic UMAC and LMAC helpers set per-channel numbers, iteration counts, SSID bitmaps, and EBS flags. Versioned UMAC channel helpers add adaptive-dwell AP-count overrides for P2P-friendly and social channels. The 6 GHz path builds short-SSID and BSSID tables, chooses active versus passive flags per channel based on PSC status, unsolicited probe response, hidden SSIDs, BSSID/SSID table pressure, PSD, and NO_LISTEN flags, and can reject a 6 GHz request if no usable channels remain.

Stop and completion handling is status/UID driven. `iwl_mvm_scan_stop()` sends LMAC or UMAC aborts via `iwl_mvm_scan_stop_wait()`, waits for completion notifications unless firmware reports the UID not found, clears running bits, and optionally notifies mac80211. Completion handlers clear `mvm->scan_status`/UID state, report regular or scheduled scan completion to mac80211, resume TCM for regular scans, cancel timeout work, update EBS health, and reset MEI-limited scan state. `iwl_mvm_report_scan_aborted()` performs similar cleanup during restart/assert flows.

## Dependencies

The file includes `linux/etherdevice.h`, `net/mac80211.h`, `linux/crc32.h`, and local iwlwifi headers `mvm.h`, `fw/api/scan.h`, `iwl-io.h`, and `iwl-utils.h`. It depends on cfg80211/mac80211 scan request structures, scan IEs, channel helpers, scheduled-scan callbacks, interface iteration, and survey reporting. Firmware dependencies include scan command IDs, UMAC/LMAC command formats, scan completion notification formats, capability flags, command-version lookup, and MVM send-command helpers.

## Integration Points

- mac80211/cfg80211 integration occurs through `ieee80211_scan_completed()`, `ieee80211_sched_scan_results()`, `ieee80211_sched_scan_stopped()`, scan requests, scan IEs, channels, VIFs, and scheduled scan plans.
- Firmware integration is through `iwl_mvm_send_cmd()`, `iwl_mvm_send_cmd_status()`, scan command IDs, scan abort commands, scan config commands, and notification handlers.
- Traffic management is paused/resumed around regular scans through `iwl_mvm_pause_tcm()` and `iwl_mvm_resume_tcm()`.
- Regulatory readiness is enforced through the LAR state before starting scans.
- MEI/CSME integration can constrain scan channels and SSIDs to a protected CSME connection and later filters scan results through `iwl_mvm_mei_scan_work()`.
- ACS support is fed by `iwl_mvm_rx_channel_survey_notif()`, which allocates/fills `mvm->acs_survey` from firmware channel survey notifications.

## Risks

- The file spans many firmware API generations. Incorrect command-size calculation, version selection, or field layout can send malformed scan commands.
- Scan status uses bitmasks plus per-UID arrays. Races or stale UID state can cause false busy responses, missed mac80211 notifications, or double completion.
- LMAC supports fewer concurrent scans than UMAC; compatibility logic that stops another scan to make room is behaviorally sensitive.
- The maximum scan IE length has a documented TODO/BUG for LMAC because the API stores both 2 GHz and 5 GHz IEs in one command; large probe requests can fail with `-ENOBUFS`.
- 6 GHz scan policy is complex and easy to regress, especially hidden SSIDs, PSC/non-PSC filtering, passive fallback, unsolicited probe-response handling, and version 17 band/PSD encoding.
- Software randomization of probe request source address only randomizes per driver-started command, not per firmware iteration.
- MEI limited-scan mutation overwrites request channels/SSIDs and relies on later result filtering; mistakes could hide legitimate scan results or fail CSME link-protection expectations.

## Test/Build Signals

- Build coverage should include configurations with and without UMAC scan capability, adaptive dwell, adaptive dwell v2, CDB, extended channel support, OCE, 6 GHz support, and scan command versions 12/14/15/16/17.
- Regular scan tests should verify successful start, completion callback, timeout cancellation, TCM pause/resume, abort notification, and restart abort reporting.
- Scheduled scan tests should cover match filtering, pass-all behavior, iteration-complete result reporting, profile configuration, delayed starts, and non-PSC 6 GHz channel filtering.
- Firmware-facing tests or traces should confirm correct command sizes from `iwl_mvm_scan_size()`, valid UID allocation/cleanup, expected abort status handling, and no unexpected LMAC completion notifications during UMAC operation.
- 6 GHz tests should include colocated scan parameters, hidden SSID support, PSC-only scheduled scans, passive-6 GHz enablement conditions, and cases where all 6 GHz channels are disabled.
