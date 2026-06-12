# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/ftm-initiator.c

## Purpose

This file implements the iwlwifi MVM Fine Timing Measurement initiator path. It translates cfg80211 peer measurement requests into versioned firmware `TOF_RANGE_REQ_CMD` payloads, tracks the active PMSR request, handles abort/restart cleanup, caches optional LCI/civic location IEs, supports secured 802.11az/PASN ranging material, and converts firmware range notifications back into `cfg80211_pmsr_result` reports.

## Important APIs/Data Structures

- Public entry points are `iwl_mvm_ftm_start()`, `iwl_mvm_ftm_abort()`, `iwl_mvm_ftm_restart()`, `iwl_mvm_ftm_range_resp()`, `iwl_mvm_ftm_lc_notif()`, `iwl_mvm_ftm_initiator_smooth_config()`, and `iwl_mvm_ftm_initiator_smooth_stop()`.
- `mvm->ftm_initiator.req`, `req_wdev`, `responses[]`, `loc_list`, `smooth.resp`, and `pasn_list` are the main persistent state used while a measurement is active.
- `struct iwl_mvm_loc_entry` stores per-peer LCI and civic report buffers; `struct iwl_mvm_smooth_entry` stores a moving RTT average; `struct iwl_mvm_ftm_pasn_entry` stores HLTK/TK/cipher/PN material for secure ranging.
- Versioned firmware command/notification structs include `iwl_tof_range_req_cmd_v5/v7/v8/v9/v11/v12/v13`, current `iwl_tof_range_req_cmd`, and response notifications v5-v9.

## Control Flow

- `iwl_mvm_ftm_start()` rejects concurrent requests, selects old or new FTM API support, dispatches to the correct `iwl_mvm_ftm_start_v*()` helper by firmware command version, and records the cfg80211 request only after the firmware command succeeds.
- Command construction is split between common request fields, per-peer channel/bandwidth translation, per-peer flags, associated STA lookup, secure ranging material, NDP parameters, HE/BSS color fields, and version-specific layout differences.
- `iwl_mvm_ftm_abort()` clears local state and sends `TOF_RANGE_ABORT_CMD` if the caller aborts the active request.
- `iwl_mvm_ftm_range_resp()` validates notification size and request ID, maps firmware peer statuses to nl80211 PMSR statuses, fills RTT/RSSI/timestamp/location fields, updates burst counters and PASN PNs, reports each peer to cfg80211, and completes/reset state on the last batch.
- `iwl_mvm_ftm_lc_notif()` parses measurement report IEs from received FTM action frames and appends LCI/civic data for later result enrichment.

## Dependencies

- mac80211/cfg80211 PMSR types, vif/link state, key iteration, BSS configuration, channel definitions, and reporting functions.
- MVM firmware command helpers such as `iwl_mvm_send_cmd_status()`, `iwl_mvm_send_cmd_pdu()`, `iwl_fw_lookup_cmd_ver()`, and `fw_has_api()`.
- Location firmware API definitions from the included MVM headers, plus constants controlling dynamic ACK, algorithms, smoothing, NDP, and secure LTF behavior.
- Kernel list allocation/freeing, RCU key lookup, endian helpers, time conversion, and Ethernet address helpers.

## Integration Points

- The cfg80211 PMSR request API is the northbound interface; cfg80211 receives per-peer reports and completion callbacks.
- Firmware `LOCATION_GROUP` commands/notifications are the southbound interface for range request, abort, location-civic reports, and per-peer range results.
- Associated-station paths integrate with MVM link state and station IDs so secure/trigger-based ranging can reference the AP STA when appropriate.
- Debugfs can force unprotected FTM behavior through `mvmvif->ftm_unprotected`, altering PMF/secure flag handling.

## Risks

- Firmware command layout is highly version-dependent; sending the wrong size or field interpretation can silently break ranging on specific firmware generations.
- The file assumes `mvm->mutex` for active request, PASN, and location-list state. Missing the mutex risks races between abort/restart and notifications.
- Location entries are accumulated until reset; failure to reset on all completion paths would leak memory or attach stale LCI/civic data.
- Secure ranging is fragile because it depends on PASN list entries, PN updates, associated-key iteration, cipher mapping, and debugfs override behavior.
- RTT smoothing intentionally modifies successful measurements, so configuration mistakes can bias user-visible distance estimates.

## Test/Build Signals

- Build signal: successful compilation needs all versioned location API structs and command constants referenced here to match the firmware API headers.
- Runtime start signal: `iwl_mvm_ftm_start()` should return `-EBUSY` for concurrent requests and 0 only after firmware accepts `TOF_RANGE_REQ_CMD`.
- Runtime response signal: `cfg80211_pmsr_report()` should be called once per firmware peer result and `cfg80211_pmsr_complete()` once when `last_report` or `last_in_batch` is set.
- Negative tests should cover unsupported channel widths, request-ID mismatch, truncated notifications, unknown peer addresses, abort paths, firmware busy status, and secure-ranging peers without key material.
