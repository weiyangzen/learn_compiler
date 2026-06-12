# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/scan.h

## Purpose
`scan.h` declares the public scan interface for the MLD op mode and defines the persistent scan state embedded in `struct iwl_mld`. It also defines the compact per-channel survey storage used to answer mac80211 survey requests after scan firmware notifications.

## Important APIs/Data Structures
The header exports scan allocation, regular scan start, scheduled scan start, scan stop, internal MLO scan, scan-abort reporting, notification handlers, and survey accessors. `enum iwl_mld_scan_status` assigns bit flags for regular, scheduled, net-detect, and internal MLO scans. `enum iwl_mld_pass_all_sched_results_states` tracks scheduled-scan result filtering behavior. `enum iwl_mld_traffic_load` classifies firmware statistics into low/medium/high load. `struct iwl_mld_scan` stores UID state, EBS state, scheduled-result mode, firmware link ID, traffic load, command buffer metadata, 6 GHz passive-scan timing, and internal MLO timing. `struct iwl_mld_survey` holds flattened per-band survey data.

## Control Flow
The header does not implement behavior, but its state fields directly drive `scan.c`: `status` and `uid_status[]` gate concurrent scans and completion handling, `cmd/cmd_size/cmd_ver` are initialized once by `iwl_mld_alloc_scan_cmd()`, and `traffic_load` is recalculated by `stats.c` before scan-type decisions.

## Dependencies
It relies on firmware constants such as `SCAN_OFFLOAD_PROBE_REQ_SIZE`, `IWL_MAX_UMAC_SCANS`, and Linux wireless types including `ieee80211_vif`, `cfg80211_scan_request`, `cfg80211_sched_scan_request`, `ieee80211_scan_ies`, `iwl_rx_packet`, and `survey_info`.

## Integration Points
`scan.h` is consumed by `scan.c` for implementation, by `stats.c` for traffic load updates, and by op-mode/mac80211 callback code for scan entry points and notification routing. The survey structures integrate firmware channel survey notifications with mac80211 `get_survey`.

## Risks
The inline template-size calculation assumes the driver-created 802.11 header, TPC IE, DS parameter IE, and SSID IE fit inside firmware probe request space; firmware API changes can invalidate this. Fields under `zeroed_on_hw_restart` must stay aligned with restart semantics, while command buffer metadata intentionally survives restart.

## Test/Build Signals
Compile-time `BUILD_BUG_ON()` validates the scan template size relationship. Runtime validation comes from scan allocation succeeding for supported firmware versions and consumers compiling against the declared notification and callback prototypes.
