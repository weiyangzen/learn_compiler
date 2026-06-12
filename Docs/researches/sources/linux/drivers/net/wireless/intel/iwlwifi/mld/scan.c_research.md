# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/scan.c

## Purpose
`scan.c` implements MLD scan command construction, scan start/stop flows, firmware scan notification handling, internal MLO scan triggering, scheduled scan profile handling, 6 GHz scan policy, and mac80211 survey reporting for the Intel `iwlwifi` MLD op mode. It translates cfg80211/mac80211 scan requests into UMAC scan firmware commands and translates firmware completion, iteration, match, and survey notifications back into mac80211 state.

## Important APIs/Data Structures
The exported entry points are `iwl_mld_alloc_scan_cmd()`, `iwl_mld_regular_scan_start()`, `iwl_mld_sched_scan_start()`, `iwl_mld_scan_stop()`, `iwl_mld_int_mlo_scan()`, notification handlers, `iwl_mld_report_scan_aborted()`, and `iwl_mld_mac80211_get_survey()`. Internal structures include `struct iwl_mld_scan_params`, which normalizes regular, scheduled, net-detect, and internal MLO scan inputs, and `struct iwl_scan_req_params_ptrs`, which abstracts versioned firmware command layouts. Firmware command support is limited to UMAC scan versions 17 and 18.

## Control Flow
Regular and internal scans pass through `_iwl_mld_single_scan_start()`: active interfaces are inspected, scan type is chosen from association/traffic/low-latency/P2P state, probe request and channel/probe/schedule parameters are built, a scan UID is allocated, `SCAN_REQ_UMAC` is sent, and `mld->scan.status` plus `uid_status[]` are updated. Scheduled scans build similar command state but also configure match profiles and non-PSC channel handling. Stop flow maps type to UID, sends `SCAN_ABORT_UMAC`, optionally waits for `SCAN_COMPLETE_UMAC`, clears status, cancels object notifications, and reports abort/stopped events to mac80211. Completion handlers validate UIDs, notify mac80211, update EBS failure state, and trigger link selection for internal MLO scans.

## Dependencies
This file depends on `mld.h`, `scan.h`, `hcmd.h`, `iface.h`, `phy.h`, `mlo.h`, `fw/api/scan.h`, firmware debug helpers, cfg80211/mac80211 scan types, RCU/wiphy-protected link lookups, and firmware capability flags such as EBS and scan channel limits.

## Integration Points
It integrates with mac80211 scan callbacks, scheduled scan callbacks, survey reporting, MLO link selection, EMLSR throughput blocking, P2P low-latency behavior, firmware notification dispatch, and `mld->channel_survey` storage. `stats.c` updates `mld->scan.traffic_load.status`, which feeds scan-type selection.

## Risks
The main risks are firmware command version drift, incorrect 6 GHz PSC/non-PSC filtering, mismatched UID/status cleanup across abort and completion races, passive/active scan policy regressions, and stale link references when a scan completes after link removal. Survey allocation is lazy and depends on band/channel mappings remaining stable.

## Test/Build Signals
Build coverage requires firmware API structures for scan versions 17/18 and kernel scan/mac80211 APIs. There is no direct KUnit scan suite in this listed set, so practical signals are compiler coverage, firmware command-version checks, runtime scan completion logs, scheduled scan callbacks, and survey data returned through `get_survey`.
