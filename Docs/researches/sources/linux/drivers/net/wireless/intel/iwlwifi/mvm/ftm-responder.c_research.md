# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/ftm-responder.c

## Purpose

This file implements the MVM FTM responder side. It enables responder operation for AP interfaces, programs responder channel/BSSID/STA/bandwidth configuration into firmware, sends dynamic LCI/civic/PASN data, clears responder PASN internal stations, restarts responder state after firmware events, and translates firmware responder statistics into cfg80211 counters.

## Important APIs/Data Structures

- Public entry points are `iwl_mvm_ftm_start_responder()`, `iwl_mvm_ftm_responder_clear()`, `iwl_mvm_ftm_restart_responder()`, and `iwl_mvm_ftm_responder_stats()`.
- `struct iwl_mvm_pasn_sta` combines a responder PASN list node, internal station, peer address, and trailing `ieee80211_key_conf`.
- `struct iwl_mvm_pasn_hltk_data` supplies PASN peer address, cipher, and HLTK material to dynamic responder configuration.
- Firmware commands include `TOF_RESPONDER_CONFIG_CMD` and `TOF_RESPONDER_DYN_CONFIG_CMD`, with bandwidth and dynamic configuration formats varying by command version.

## Control Flow

- `iwl_mvm_ftm_start_responder()` validates AP responder state, snapshots the RCU channel context, updates the PHY context, sends the responder config command, and optionally sends dynamic LCI/civic parameters from `bss_conf->ftmr_params`.
- `iwl_mvm_ftm_responder_cmd()` builds the static responder command, chooses command size by version, sets channel/band/BSSID/broadcast STA, adds BSS color and non-TB timing for newer firmware, enables NDP params for version 8+, and maps channel width through v1 or v2 helpers.
- `iwl_mvm_ftm_responder_dyn_cfg_cmd()` dispatches dynamic config to v2 or v3 formats. v2 sends aligned LCI/civic IE data as a second host-command fragment; v3 embeds fixed buffers and can also carry PASN peer HLTK data.
- `iwl_mvm_ftm_responder_clear()` walks `mvm->resp_pasn_list` and removes keys, station IDs, internal station allocations, and list entries.
- `iwl_mvm_ftm_responder_stats()` classifies firmware stats as success, partial, failed, ASAP/non-ASAP, trigger errors, duplicate/rescheduled, and out-of-window counts.

## Dependencies

- cfg80211/mac80211 AP state, channel contexts, responder params, and responder stats structures.
- MVM station/key helpers such as `iwl_mvm_sec_key_del_pasn()`, `iwl_mvm_mld_rm_sta_id()`, `iwl_mvm_rm_sta_id()`, and `iwl_mvm_dealloc_int_sta()`.
- PHY context programming through `iwl_mvm_phy_ctxt_changed()`.
- Firmware capability/version lookup and command sending through `iwl_fw_lookup_cmd_ver()`, `iwl_mvm_send_cmd_pdu()`, and `iwl_mvm_send_cmd()`.

## Integration Points

- AP interface setup calls into `iwl_mvm_ftm_start_responder()` when `bss_conf->ftm_responder` is enabled.
- The responder uses the AP link broadcast STA ID, so it depends on AP/link station setup having completed.
- Dynamic LCI/civic fields come directly from mac80211's `ieee80211_ftm_responder_params`.
- Firmware responder stats update `mvm->ftm_resp_stats`, which cfg80211 can expose to userspace.

## Risks

- RCU channel context is dereferenced and copied under the assumption that `mvm->mutex` serializes meaningful changes after unlock; null context would be unsafe if caller sequencing changes.
- Command versions differ in width encoding, command size, and available fields, so version regressions can produce firmware rejects or missing capabilities.
- Dynamic LCI/civic sizes must fit firmware buffers; off-by-two IE header accounting or alignment mistakes can corrupt command payloads.
- PASN cleanup has to delete keys before removing station IDs and freeing internal station storage.
- Responder start is limited to active non-P2P AP mode; callers that try STA/P2P-device/GO-like paths receive errors.

## Test/Build Signals

- Build signal: the file requires responder config command structs and flags from the location firmware API and station/key helpers from MVM.
- Start-path tests should exercise AP validation, supported widths from 20 MHz through version-gated 160 MHz, missing responder params, and too-large LCI/civic data.
- Restart/clear tests should verify PASN station list cleanup is idempotent and removes firmware station IDs through the correct MLD or non-MLD API.
- Stats tests should feed representative firmware flags and success counts, then verify increments in `cfg80211_ftm_responder_stats`.
