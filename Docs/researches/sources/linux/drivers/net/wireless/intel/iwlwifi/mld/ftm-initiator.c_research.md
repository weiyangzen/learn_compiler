# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/ftm-initiator.c

## Purpose
This file implements cfg80211 PMSR/FTM initiator support for MLD. It converts ranging requests into firmware TOF range commands, tracks one active request, handles firmware range responses, reports per-peer results, completes requests, and fails pending requests during restart cleanup.

## Important APIs/data structures
Public APIs are `iwl_mld_ftm_start()`, `iwl_mld_handle_ftm_resp_notif()`, and `iwl_mld_ftm_restart_cleanup()`. It fills `struct iwl_tof_range_req_cmd` and `struct iwl_tof_range_req_ap_entry`, consumes `struct iwl_tof_range_rsp_ntfy`, and reports `struct cfg80211_pmsr_result`. Active request state lives in `mld->ftm_initiator`.

## Control flow
Start rejects concurrent requests and oversized peer lists, fills common initiator flags, timeout, randomized MAC template/mask, associated BSSID/TSF MAC selection, then fills each target with channel/bandwidth format, BSSID, burst parameters, LCI/civic/ASAP/TB/non-TB/LMR/PMF flags, STA ID when associated, NDP parameters, measurement timing, and beacon interval. It sends `TOF_RANGE_REQ_CMD` and records the request on success. Response handling validates request ID and AP count, matches firmware BSSIDs to request peers, maps firmware statuses to cfg80211 PMSR statuses/failure reasons, fills RSSI/RTT fields, reports each result, increments burst counters, and completes/reset state on the last batch. Restart cleanup reports final failure for every pending peer.

## Dependencies
The file depends on cfg80211 PMSR/FTM types, mac80211 vif state, MLD interface and PHY helpers, firmware location API structures, firmware capability checks, constants from `constants.h`, and host command sending.

## Integration points
cfg80211/mac80211 ranging callbacks call `iwl_mld_ftm_start()`. Firmware notification dispatch calls `iwl_mld_handle_ftm_resp_notif()`. Restart/error paths call cleanup to complete cfg80211 requests.

## Risks
Only one active request is supported. Unsupported channel widths return `-EINVAL`. Request cookie is truncated to an 8-bit firmware request ID for validation. Host time currently uses boottime rather than converting firmware timestamp. Several TODOs remain for unprotected debugfs, secured ranging, response command status, and beacon interval.

## Test/build signals
Signals include successful command submission for valid peers, `-EBUSY` on overlap, response-to-peer matching, cfg80211 reports for success/timeout/no-response/busy/failure, final completion on last batch, and failure reports during restart cleanup.
