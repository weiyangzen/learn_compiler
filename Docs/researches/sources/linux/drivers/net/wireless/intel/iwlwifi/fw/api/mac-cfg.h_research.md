# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/mac-cfg.h

## Purpose

This header defines the newer MLD-oriented MAC configuration firmware API for iwlwifi. It covers MAC contexts, link contexts, station configuration/removal, low-latency mode, channel-switch/session protection notifications, TWT, EMLSR/ESR events, and NAN setup/notifications.

## Important APIs/Data Structures

- `enum iwl_mac_conf_subcmd_ids` maps MAC configuration group commands and notifications, including `MAC_CONFIG_CMD`, `LINK_CONFIG_CMD`, `STA_CONFIG_CMD`, `AUX_STA_CMD`, `STA_REMOVE_CMD`, `ROC_CMD`, `TWT_OPERATION_CMD`, and NAN/beacon/channel-switch notifications.
- Probe response and missed-profile notifications use `iwl_p2p_noa_attr`, `iwl_probe_resp_data_notif`, and `iwl_missed_vap_notif`.
- Channel switch APIs include `iwl_chan_switch_te_cmd`, `iwl_cancel_channel_switch_cmd`, `iwl_channel_switch_start_notif*`, and `iwl_channel_switch_error_notif*`.
- MAC context configuration is represented by `iwl_mac_client_data`, `iwl_mac_p2p_dev_data`, `iwl_mac_nan_data`, `iwl_mac_config_cmd_v3`, and current `iwl_mac_config_cmd`.
- Link context configuration is centered on `enum iwl_link_ctx_modify_flags`, `iwl_npca_params`, and `struct iwl_link_config_cmd`.
- Station management uses `enum iwl_fw_sta_type`, `iwl_sta_cfg_cmd_v1`, `iwl_sta_cfg_cmd_v2`, current `iwl_sta_cfg_cmd`, `iwl_aux_sta_cmd`, `iwl_remove_sta_cmd`, and `iwl_mvm_sta_disable_tx_cmd`.
- Power-save/wireless features include `iwl_twt_operation_cmd`, ESR notification structs, missed-beacon notifications, and NAN commands/notifications.

## Control Flow

The typical setup sequence is MAC configuration, link configuration, then station configuration. Later operations modify link fields through `modify_mask`, add or remove station table entries, toggle per-station TX, start TWT operations, and process firmware notifications for channel switching, missed beacons, ESR state, ROC/session protection, and NAN discovery windows. For link modification, the control flow is field-mask driven: only fields selected by `enum iwl_link_ctx_modify_flags` should be treated as changed.

## Dependencies

The header includes `mac.h`, reusing base MAC types, QoS structures, access categories, filter/protection concepts, and HE helper structs such as `iwl_he_backoff_conf`. It also relies on Ethernet address length and kernel bit/endian types from the included dependency chain.

## Integration Points

This file is the bridge between high-level virtual interfaces and firmware MLD objects. It integrates with station table allocation, PHY context IDs, link IDs, beacon/channel switch handling, HE/EHT/UHR capability programming, NAN management/data interfaces, and TWT/EMLSR state machines.

## Risks

The API has several version overlays and unions. Confusing `link_id`, `mac_id`, `id_and_color`, and `link_mask` can route commands to the wrong firmware object. `modify_mask` misuse can make firmware ignore desired changes or apply stale fields. NAN variable-length beacon data requires careful length construction. `IWL_FW_MAX_ACTIVE_LINKS_NUM`, `IWL_FW_MAX_LINK_ID`, and the station type semantics are hard limits that callers must respect.

## Test/Build Signals

Build validation checks that all packed command layouts and shared types still match callers. Runtime signals include successful MAC/link/STA add-modify-remove command responses, channel switch notifications with expected link IDs, missed-beacon reporting, TWT negotiation behavior, and NAN cluster/DW notifications.
