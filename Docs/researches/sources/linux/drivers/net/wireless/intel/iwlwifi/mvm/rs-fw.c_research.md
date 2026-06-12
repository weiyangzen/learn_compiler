# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/rs-fw.c

## Purpose

`rs-fw.c` implements the firmware-offloaded transmit-rate-control path for the Intel iwlwifi MVM driver. Instead of running the full software rate-scaling state machine in the host driver, it translates mac80211 station/link capabilities into `TLC_MNG_CONFIG_CMD` firmware configuration, handles TLC update notifications from firmware, initializes per-link firmware RS state, and provides the firmware-mode entry points declared in `rs.h`.

The file is specific to modern TLC offload and covers non-HT, HT, VHT, HE, and EHT capability translation. It also computes maximum A-MSDU/MPDU limits used by aggregation and checksum-offload decisions.

## Important APIs/Data Structures

- `iwl_mvm_rs_fw_rate_init()` is the main configuration API. It builds an `iwl_tlc_config_cmd_v4`, selects a compatible older command layout when firmware command version is below 4, and sends `WIDE_ID(DATA_PATH_GROUP, TLC_MNG_CONFIG_CMD)` asynchronously.
- `iwl_mvm_tlc_update_notif()` consumes `struct iwl_tlc_update_notif` from firmware, updates the last reported rate in `struct iwl_lq_sta_rs_fw`, and applies firmware-selected A-MSDU enablement/size to `mvmsta`, `link_sta->agg`, and mac80211 aggregate recalculation.
- `rs_fw_get_max_amsdu_len()` maps peer capabilities and current band to a safe MPDU length. It handles 6 GHz HE 6 GHz capability, 2.4 GHz EHT MAC capability, VHT max MPDU capability, HT max A-MSDU capability, and legacy no-A-MSDU fallback.
- `iwl_mvm_rs_add_sta_link()` and `iwl_mvm_rs_add_sta()` initialize persistent firmware-RS per-link fields in `struct iwl_lq_sta_rs_fw`.
- The key output structure is `struct iwl_tlc_config_cmd_v4`: `sta_id`, `max_ch_width`, `mode`, `chains`, `sgi_ch_width_supp`, `flags`, `non_ht_rates`, `ht_rates`, `max_mpdu_len`, and `max_tx_op`.

## Control Flow

Firmware RS initialization starts in `iwl_mvm_rs_fw_rate_init()`. The function gathers the supported band, peer link capabilities, HE/EHT iftype capabilities for the local device, max A-MSDU length, MLO link ID, and MVM station/link state. It computes channel width from `link_sta->bandwidth`, clamps unauthorized stations to 20 MHz, derives STBC/LDPC/DCM/extra-EHT-LTF flags, converts valid TX antennas to firmware chain bits, and enables MPDU length only when checksum support allows it.

After resolving the `iwl_mvm_link_sta` under RCU and clearing non-persistent RS state, the function calls `rs_fw_set_supp_rates()`. That helper always fills legacy/non-HT rates from `link_sta->supp_rates[sband->band]` and then chooses exactly one higher mode in priority order: EHT, HE, VHT, HT, or non-HT. Each mode-specific helper intersects peer receive capability with local transmit capability and stores per-NSS, per-bandwidth MCS masks in `cmd->ht_rates`.

The EHT path normalizes 20 MHz-only capability handling, fills MCS 0-7/8-9/10-11/12-13 masks for NSS1/NSS2, and stops widening when `cmd->max_ch_width` cannot support the next bandwidth. HE and VHT paths similarly cap by peer RX NSS, local TX MCS maps, static SMPS, and bandwidth restrictions such as VHT MCS9 being unavailable at 20 MHz.

Once the command is filled, `iwl_mvm_rs_fw_rate_init()` updates mac80211 aggregation limits, copies `mvmvif->max_tx_op`, logs the command, picks the firmware ABI variant, and sends it with `iwl_mvm_send_cmd_pdu()`. TLC notifications then asynchronously update `last_rate_n_flags` and A-MSDU state.

## Dependencies

This file depends directly on `rs.h`, `fw-api.h`, `sta.h`, `iwl-op-mode.h`, and `mvm.h`. It uses mac80211 structures such as `struct ieee80211_vif`, `struct ieee80211_sta`, `struct ieee80211_link_sta`, `struct ieee80211_bss_conf`, `struct ieee80211_supported_band`, and HE/EHT/VHT/HT capability structures.

Important external helpers include `iwl_mvm_get_valid_tx_ant()`, `iwl_mvm_sta_from_mac80211()`, `iwl_mvm_vif_from_mac80211()`, `iwl_mvm_is_csum_supported()`, `iwl_mvm_max_amsdu_size()`, `ieee80211_get_he_iftype_cap_vif()`, `ieee80211_get_eht_iftype_cap_vif()`, `ieee80211_get_vht_max_nss()`, `ieee80211_sta_recalc_aggregates()`, `iwl_fw_lookup_cmd_ver()`, and `iwl_mvm_send_cmd_pdu()`.

## Integration Points

- `rs.c` dispatches to this path from `iwl_mvm_rs_rate_init()` when `iwl_mvm_has_tlc_offload(mvm)` is true.
- `rs.h` exposes the firmware-mode functions and `struct iwl_lq_sta_rs_fw`.
- Station add/link add flows call `iwl_mvm_rs_add_sta()` or `iwl_mvm_rs_add_sta_link()` so firmware RS persistent state exists before rate init and notifications.
- Firmware notification dispatch routes TLC update notifications to `iwl_mvm_tlc_update_notif()`.
- Aggregation behavior integrates with mac80211 through `link_sta->agg.max_amsdu_len`, `max_rc_amsdu_len`, `max_tid_amsdu_len[]`, and `ieee80211_sta_recalc_aggregates()`.

## Risks

- Capability intersection is subtle across HT/VHT/HE/EHT and across 20/40/80/160/320 MHz. A wrong mask can advertise rates firmware later cannot use or can disable valid rates.
- Static SMPS and `rx_nss` must be honored consistently; missing either can allow invalid NSS.
- `rs_fw_get_max_amsdu_len()` depends on the current channel being present in `link_conf->chanreq.oper.chan`; the code warns and falls back when it is absent.
- TLC update notification handling relies on RCU mappings from firmware station ID to mac80211/link station. Station removal races are expected and intentionally logged at debug level, but wrong dereference discipline would be unsafe.
- Command ABI compatibility is version-gated manually. Adding fields to `iwl_tlc_config_cmd_v4` or changing firmware versions requires careful downgrade behavior for v3 and older firmware.
- `rs_fw_tx_protection()` is intentionally unimplemented and always returns success, so callers expecting RTS/CTS changes under TLC offload will not get actual firmware behavior.

## Test/Build Signals

Build coverage should include `CONFIG_IWLWIFI`, `CONFIG_IWLMVM`, and both with and without debugfs/mac80211 debugfs paths. Useful compile signals are warnings around enum conversions, endian annotations, and structure-size changes in the versioned TLC commands.

Runtime validation should watch `IWL_DEBUG_RATE` logs for `TLC CONFIG CMD` fields, verify firmware accepts `TLC_MNG_CONFIG_CMD`, and exercise association/reassociation across HT, VHT, HE, EHT, 6 GHz, static SMPS, and varying bandwidths. A-MSDU updates should be checked through aggregate recalculation and per-TID max A-MSDU lengths after TLC notifications.
