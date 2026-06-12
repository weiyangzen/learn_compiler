# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/utils.c

## Purpose
This file provides shared MVM utility routines for firmware command delivery, rate conversion, antenna selection, statistics collection, SMPS and low-latency policy, traffic classification monitoring, vif lookup helpers, system time sampling, link/channel helpers, and firmware-rate format conversion.

## Important APIs/data structures
- `iwl_mvm_send_cmd()`, `iwl_mvm_send_cmd_pdu()`, `iwl_mvm_send_cmd_status()`, and `iwl_mvm_send_cmd_pdu_status()` wrap transport command submission and normalize RFKILL/EHOSTDOWN behavior.
- Rate helpers include `iwl_mvm_legacy_hw_idx_to_mac80211_idx()`, `iwl_mvm_legacy_rate_to_mac80211_idx()`, `iwl_mvm_mac80211_idx_to_hwrate()`, `iwl_mvm_v3_rate_from_fw()`, and `iwl_mvm_v3_rate_to_fw()`.
- Antenna and AC helpers include `first_antenna()`, `iwl_mvm_next_antenna()`, and `iwl_mvm_mac80211_ac_to_ucode_ac()`.
- Firmware/statistics helpers include `iwl_mvm_rx_fw_error()`, `iwl_mvm_send_lq_cmd()`, `iwl_mvm_request_statistics()`, `iwl_mvm_request_periodic_system_statistics()`, and `iwl_mvm_accu_radio_stats()`.
- Policy helpers include `iwl_mvm_update_smps()`, `iwl_mvm_rx_diversity_allowed()`, `iwl_mvm_update_low_latency()`, `iwl_mvm_recalc_tcm()`, `iwl_mvm_pause_tcm()`, and `iwl_mvm_resume_tcm()`.
- Lookup/time helpers include `iwl_mvm_get_bss_vif()`, `iwl_mvm_get_vif_by_macid()`, `iwl_mvm_is_vif_assoc()`, `iwl_mvm_get_systime()`, `iwl_mvm_get_sync_time()`, `iwl_mvm_have_links_same_channel()`, and `iwl_mvm_vif_is_active()`.

## Control flow
Command wrappers assert that synchronous commands hold `mvm->mutex`, submit through `iwl_trans_send_cmd()`, and hide RFKILL or host-down failures unless the caller requested a response SKB. Status-command wrappers force `CMD_WANT_SKB`, validate the response payload, extract firmware status, and free the response.

Statistics requests select either the newer `SYSTEM_STATISTICS_CMD` path or the legacy `STATISTICS_CMD` path based on firmware command/notification versions. Newer requests wait for `SYSTEM_STATISTICS_END_NOTIF`; older requests either parse a direct response or wait for `STATISTICS_NOTIFICATION`. When clearing, accumulated radio counters are updated after the request succeeds.

SMPS and low-latency logic merges multiple driver requests per link or per vif, sends firmware low-latency commands when dynamic quota is supported, updates quotas, triggers BT coexistence changes, and refreshes power state. The TCM flow records TX/RX airtime and packet counts, periodically computes per-MAC, per-band, and global traffic load, toggles traffic-caused low latency, updates scan configuration, and detects APs that use U-APSD without expected aggregation.

Rate conversion functions normalize legacy, HT, VHT, and HE rate encodings between older firmware format and the v3 format used internally by newer MVM code. Time helpers temporarily disable power save before reading GP2/system time and pair it with boottime or realtime clock samples when requested.

## Dependencies
This file depends on MVM mutex and TCM locks, mac80211 interface iteration APIs, firmware command metadata lookup, notification wait infrastructure, firmware capability bits, power/quota/BT/scan helpers, and kernel timing primitives such as `jiffies`, delayed work, RCU, and EWMA. Rate conversion relies on firmware rate masks from `fw/api/rs.h` and local PLCP mapping helpers. Statistics paths depend on notification payload versions and on `iwl_mvm_handle_rx_statistics()` outside this file.

## Integration points
The utilities are used broadly by TX, RX, mac80211 callbacks, power management, scan, rate control, and firmware startup paths. Command wrappers are the common synchronous/asynchronous gateway from MVM into the transport. TCM results feed quota decisions, scan configuration, low-latency firmware state, and U-APSD connection-loss handling. VIF lookup helpers bridge mac80211 interface iteration with firmware MAC IDs, and rate conversion feeds TX status/rate-control reporting.

## Risks
The command wrappers intentionally mask some RFKILL and suspend/resume errors, so callers that need response buffers must set `CMD_WANT_SKB` correctly. Statistics logic is firmware-version-sensitive and can time out if notifications change or are delayed. TCM uses lockless and delayed-work interactions with explicit memory barriers; changing timing or clearing order can leave stale load state or miss low-latency disable. Rate conversion has many bitfield translations and warns on unsupported HE-to-old-format generation; incorrect masks can silently report wrong rates to mac80211 or rate scaling.

## Test/build signals
Build coverage should include MVM with command response, statistics, debug, and IPv4/IPv6-capable configurations. Runtime signals include successful synchronous command assertions under `mvm->mutex`, statistics requests completing within their timeout, correct low-latency toggling under voice/video traffic, no unexpected connection loss from U-APSD detection, sane rate reporting in TX status/radiotap, and stable suspend/resume or RFKILL behavior. Useful targeted tests include firmware restart during statistics requests, multiple active links with SMPS requests, traffic-idle transitions in TCM, and legacy/new firmware rate-version devices.
