# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/sta.h

## Purpose

`sta.h` defines the firmware ABI for station table management, station security keys, legacy WEP keys, management multicast keys, and EOSP notifications. The firmware station table is the central object for per-peer TX/RX behavior, aggregation state, power-save handling, security material, and station type.

## Important APIs and Data Structures

- `iwl_sta_flags` encodes per-station capabilities and state: reduced TX power, TX disable, power-save, authentication/association class, RTS MIMO protection, maximum A-MPDU size, A-MPDU density, channel width, and MIMO capability.
- `iwl_sta_key_flag` encodes cipher type and key metadata for WEP, CCMP, TKIP, extended ciphers, GCMP, CMAC, key index, multicast, MFP, SPP A-MSDU, and key validity.
- `iwl_sta_modify_flag`, `iwl_sta_mode`, and `iwl_sta_sleep_flag` select add vs. modify behavior and the station fields being changed.
- `iwl_mvm_add_sta_cmd_v7` and `iwl_mvm_add_sta_cmd` are versioned ADD/modify station commands. They include MAC context, address, station ID, modify mask, flags/mask pair, BA add/remove fields, sleep state, association ID, beamforming flags, queue mask, station type, RX BA window, service period length, and U-APSD ACs.
- `iwl_sta_type` distinguishes link, general-purpose, multicast, TDLS, and auxiliary stations.
- Key commands include `iwl_mvm_add_sta_key_common`, `iwl_mvm_add_sta_key_cmd_v1`, `iwl_mvm_add_sta_key_cmd`, `iwl_mvm_mgmt_mcast_key_cmd_v1`, `iwl_mvm_mgmt_mcast_key_cmd`, `iwl_mvm_wep_key`, and `iwl_mvm_wep_key_cmd`.
- `iwl_mvm_add_sta_rsp_status` defines ADD_STA result bits, `iwl_mvm_rm_sta_cmd` removes a station, and `iwl_mvm_eosp_notification` reports firmware end-of-service-period state.

## Control Flow

Station setup starts with an ADD_STA command that allocates or modifies a firmware station table entry. Later changes use the same command with `STA_MODE_MODIFY` and `modify_mask` to update targeted fields such as TID disable, U-APSD ACs, BA sessions, protection thresholds, or queue ownership. Security material is installed through station key or management multicast key commands after the station identity exists. Removal sends `iwl_mvm_rm_sta_cmd`. Firmware reports ADD_STA status and can later send EOSP notifications for U-APSD/service-period accounting.

## Dependencies

The header relies on kernel endian types, `BIT()`, `ETH_ALEN`, and station/MAC context identifiers defined elsewhere in iwlwifi firmware APIs. It also depends conceptually on TX queue APIs for `tfd_queue_msk`, aggregation configuration, and station ID use in TX/RX descriptors.

## Integration Points

Station commands integrate with mac80211 peer lifecycle, authentication/association state, key installation, aggregation setup and teardown, U-APSD power-save delivery, TDLS station creation, multicast/general-purpose station setup for AP mode, auxiliary stations for scan/ROC, and TX queue assignment.

## Risks

The command is highly stateful. Incorrect flag masks can unintentionally change station capabilities; wrong station type or MAC context can bind traffic to the wrong firmware object; key flags can install material with the wrong cipher or key index; BA add/remove fields must match reorder state. Version differences between v7 and newer commands affect layout and fields, so command-size selection must match firmware capability.

## Test and Build Signals

Build signals are successful compilation of station/key command builders and no packed-layout warnings. Runtime validation should cover station add/modify/remove, key install for supported ciphers, multicast and management key setup, RX BA session creation/removal, U-APSD/EOSP behavior, TDLS station type use, auxiliary station use, and negative ADD_STA responses such as station table overload or modifying a missing station.
