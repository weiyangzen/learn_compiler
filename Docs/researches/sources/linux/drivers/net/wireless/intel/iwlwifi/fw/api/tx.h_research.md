# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/tx.h

## Purpose

`tx.h` defines the iwlwifi firmware transmit ABI: TX command layouts, transmit flags, security/offload controls, TX response status, aggregation status, BA notifications, beacon templates, TX path flush commands, and scheduler queue configuration. It is the transmit-side counterpart to RX descriptors and station/queue setup.

## Important APIs and Data Structures

- `iwl_tx_flags`, `iwl_tx_cmd_flags`, `iwl_tx_pm_timeouts`, `iwl_tx_cmd_sec_ctrl`, and `iwl_tx_offload_assist_flags_pos` encode protection, ACK policy, rate source, Bluetooth priority, sequence handling, encryption, checksum offload, A-MSDU, padding, and power-management behavior.
- TX command versions include `iwl_tx_cmd_v6_params`, `iwl_tx_cmd_v6`, `iwl_dram_sec_info`, `iwl_tx_cmd_v9`, and current `iwl_tx_cmd`. They carry payload length, offload assist, flags, DRAM scratch/security info, rate, station ID, security control, retry limits, TID, lifetime, and the 802.11 header.
- `iwl_tx_status`, `iwl_tx_agg_status`, and `agg_tx_status` define completion outcomes for single frames and aggregation.
- TX responses are versioned as `iwl_tx_resp_v3` and `iwl_tx_resp`, carrying frame counts, retry/failure counters, initial rate, wireless media time, TFD/sequence/byte/TLC metadata, queue, and status.
- BA-related structures include `iwl_mvm_ba_notif`, `iwl_compressed_ba_tfd`, `iwl_compressed_ba_ratid`, `iwl_mvm_ba_resp_flags`, and `iwl_compressed_ba_notif`.
- Beacon template structures include `iwl_mac_beacon_cmd_v6`, `iwl_mac_beacon_cmd_v7`, `iwl_mac_beacon_cmd`, beacon flag enums, `iwl_beacon_notif`, and extended beacon notifications.
- Flush and scheduler structures include `iwl_tx_path_flush_cmd_v1`, `iwl_tx_path_flush_cmd`, `iwl_tx_path_flush_cmd_rsp`, `iwl_scd_cfg_actions`, `iwl_scd_txq_cfg_cmd`, and `iwl_scd_txq_cfg_rsp`.

## Control Flow

Transmit flow starts when the driver builds a TX command with station ID, flags, rate/offload/security metadata, and the 802.11 header/payload association. Firmware transmits the frame or aggregation, applies retry/protection/security/offload policy, and returns a TX response or BA notification. Aggregated traffic also uses compressed BA notifications to update TFD and RA-TID queues. AP/GO beaconing uses beacon template commands and receives beacon notifications. Flush commands drain per-station/TID queues, and SCD queue commands configure scheduler ownership and aggregation windows.

## Dependencies

The header includes `<linux/ieee80211.h>` for `struct ieee80211_hdr`. It depends on common kernel endian types, station IDs from `sta.h` users, rate encodings, TX queue identifiers, and firmware command-version selection. TDLS embeds `iwl_tx_cmd`, making this header a dependency for TDLS templates.

## Integration Points

TX ABI integrates with mac80211 TX, rate control, encryption/key handling, checksum offload, station management, aggregation/BA sessions, queue allocation, AP beacon templating, P2P/TDLS template transmission, Bluetooth coexistence policy, and debug/flush paths. Queue and station identifiers join it tightly with `sta.h`, `txq.h`, and RX BA/reorder state.

## Risks

Packed command versions and status encodings are high risk. Using the wrong TX command version can misplace fields after `dram_info` or the header. Security/offload flags must match installed keys and packet layout, especially with padding, A-MSDU, and checksum offload. Aggregation status, queue indexes, and SSN values must stay synchronized with BA state or queues can stall. Beacon template offsets must match the frame bytes exactly.

## Test and Build Signals

Build validation should cover all TX command users, TDLS beacon/template users, and queue flush/SCD command builders. Runtime validation should cover unicast data, management frames, encrypted frames, checksum offload, A-MSDU, aggregation success/failure, BA notifications, beacon updates, queue flush responses, retry/status reporting, and scheduler queue configuration.
