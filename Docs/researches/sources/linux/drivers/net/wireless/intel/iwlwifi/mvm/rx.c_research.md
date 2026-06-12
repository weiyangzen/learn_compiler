# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/rx.c

## Purpose

`rx.c` handles legacy MVM receive-path notifications and statistics processing for iwlwifi. It stores PHY metadata for subsequent MPDU notifications, converts firmware RX status into mac80211 `ieee80211_rx_status`, builds SKBs for mac80211 delivery, updates RSSI/TCM/checksum/debug statistics, parses several generations of firmware statistics notifications, and handles BA window status notifications.

The file is not the newer RXMQ path; it is the classic RX MPDU/statistics handling path for firmware APIs that report PHY and MPDU information separately.

## Important APIs/Data Structures

- `iwl_mvm_rx_rx_phy_cmd()` handles `REPLY_RX_PHY_CMD`, copies PHY metadata into `mvm->last_phy_info`, increments `mvm->ampdu_ref`, and updates debug A-MPDU counters.
- `iwl_mvm_rx_rx_mpdu()` handles `REPLY_RX_MPDU_CMD`, validates payload sizes, reads the associated `mvm->last_phy_info`, fills `struct ieee80211_rx_status`, locates the source station, handles decryption status, TCM, RSSI, checksum, rate decoding, and finally passes the packet to mac80211.
- `iwl_mvm_pass_packet_to_mac80211()` creates an SKB with alignment/head-frag choices optimized for mac80211 and network stack processing, then calls `ieee80211_rx_napi()`.
- `iwl_mvm_set_mac80211_rx_flag()` translates firmware crypto/MIC/ICV status to `RX_FLAG_DECRYPTED`, crypto header length, or drop decision.
- `iwl_mvm_handle_rx_statistics()`, `iwl_mvm_handle_rx_statistics_tlv()`, `iwl_mvm_handle_rx_system_oper_stats()`, and `iwl_mvm_handle_rx_system_oper_part1_stats()` parse legacy, TLV, and system statistics notifications.
- `iwl_mvm_window_status_notif()` forwards BA window filtered-frame bitmaps to mac80211 with `ieee80211_mark_rx_ba_filtered_frames()`.
- Local iterator payloads `struct iwl_mvm_stat_data` and `struct iwl_mvm_stat_data_all_macs` carry statistics data into mac80211 interface iteration callbacks.

## Control Flow

Firmware first sends PHY metadata to `iwl_mvm_rx_rx_phy_cmd()`, which stores it globally in `mvm->last_phy_info`. The later MPDU handler assumes that stored metadata describes the current packet or A-MPDU.

`iwl_mvm_rx_rx_mpdu()` validates the MPDU notification length, extracts the 802.11 header and trailing firmware status word, allocates a small SKB, and initializes `IEEE80211_SKB_RXCB(skb)`. It marks failed FCS/FIFO status for monitor-mode visibility, copies timing/channel/band/signal data from PHY info, and uses RCU to find the station either from firmware station ID or source address. Multicast encrypted frames before station authorization are dropped early.

The MPDU handler then validates hardware decryption status, handles CSA unblock cases, updates last RSSI through `rs_update_last_rssi()`, triggers low-RSSI firmware debug collection on beacons, updates TCM for unicast data, and marks RX checksum success when supported. It decodes preamble, A-MPDU reference, bandwidth, SGI, LDPC, HT/VHT/legacy rate fields, optional beamforming/STBC flags, and debug frame statistics. Beacons and probe responses update scheduled-scan state and boot-time timestamp before the packet is delivered to mac80211.

Statistics handling has multiple branches. New system operational notifications are version-checked and update per-link beacon stats, per-station average energy, per-phy channel load, TCM airtime/bytes when statistics were cleared, and radio RX/TX time. Legacy `STATISTICS_NOTIFICATION` parsing first checks whether system-statistics command support makes the legacy notification obsolete, then chooses pre-TLV, TLV v14, or TLV v15 layouts. All paths update beacon/CQM/BT-coex RSSI state, radio time counters, average station energy, debug triggers, and TCM data when the firmware marks the statistics as cleared.

## Dependencies

The file includes `linux/unaligned.h`, `linux/etherdevice.h`, `linux/skbuff.h`, `iwl-trans.h`, `mvm.h`, and `fw-api.h`. It depends on mac80211 RX APIs, RCU station/vif mappings, MVM TCM data structures, firmware statistics layouts, firmware debug trigger APIs, BT coexistence RSSI event handling, and rate conversion helpers.

Important external calls include `rs_update_last_rssi()`, `iwl_mvm_hwrate_to_tx_rate()` indirectly through rate definitions, `iwl_mvm_legacy_rate_to_mac80211_idx()`, `iwl_mvm_sta_modify_disable_tx_ap()`, `iwl_mvm_bt_rssi_event()`, `iwl_fw_dbg_trigger_on()`, `iwl_fw_dbg_collect_trig()`, `iwl_mvm_update_frame_stats()`, and mac80211 station/interface iteration functions.

## Integration Points

- Firmware RX notification dispatch routes PHY, MPDU, statistics, system operational statistics, and BA window notifications into this file.
- mac80211 receives completed frames through `ieee80211_rx_napi()` with populated `ieee80211_rx_status`.
- Rate control receives RSSI feedback via `rs_update_last_rssi()` on station-associated packets.
- TCM and U-APSD non-aggregation detection are updated from both live RX packets and cleared statistics notifications.
- BT coexistence and CQM RSSI notifications are triggered from beacon-filter average energy updates.
- Debug infrastructure receives low-RSSI and statistics triggers, plus optional RX frame counters under `CONFIG_IWLWIFI_DEBUGFS`.

## Risks

- `mvm->last_phy_info` couples PHY and MPDU notifications. Any firmware ordering change or concurrent path issue could associate an MPDU with stale PHY data.
- RX buffer/SKB construction uses page stealing and offset arithmetic; bad length validation or offset math would risk corrupted SKBs.
- Crypto status translation is security-sensitive. Incorrect MIC/ICV handling could drop valid frames or accept invalid decrypted frames.
- Statistics parsing supports many firmware ABI layouts. Version, size, and endian handling must stay synchronized with `fw-api.h`.
- RSSI zero and negative-energy conventions are subtle; beacon signal updates affect CQM notifications, BT coexistence, and station average energy.
- TCM airtime/byte updates are intentionally skipped unless statistics were cleared to avoid double counting; changing that rule could distort traffic classification.
- Legacy rate decoding drops frames if the firmware rate cannot map to a mac80211 index.

## Test/Build Signals

Build coverage should include old/new RX API combinations, TLV statistics versions 14 and 15, system statistics notification versions checked in this file, and `CONFIG_IWLWIFI_DEBUGFS`. Useful warning signals include unaligned access, endian conversions, structure-size assumptions, and enum/rate field extraction.

Runtime validation should include encrypted CCMP/TKIP/WEP/extended-encryption frames, multicast-before-authorization behavior, HT/VHT/legacy RX rate reporting, A-MPDU reference grouping, checksum-offload marking, CQM threshold notifications, BT RSSI events, statistics-clear TCM updates, and BA filtered-frame notification delivery to mac80211.
