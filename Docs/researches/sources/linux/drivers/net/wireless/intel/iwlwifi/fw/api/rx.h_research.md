# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/rx.h

## Purpose

`rx.h` defines the firmware-to-driver receive ABI for Intel iwlwifi devices. It covers legacy pre-9000 RX metadata, modern MPDU descriptors, no-data PHY notifications, frame release notifications, RSS/RFH queue setup, power-save state notifications, BA window reporting, beacon-filter reports, and PHY air-sniffer metadata. The header is data-definition heavy: it does not implement receive logic, but it fixes the packed layout, bit assignments, and versioned structures that receive-path code must decode.

## Important APIs and Data Structures

- Legacy RX structures include `iwl_rx_phy_info`, `iwl_rx_mpdu_res_start`, `iwl_rx_phy_flags`, and `iwl_mvm_rx_status`. These describe PHY counters, channel/rate information, frame byte count, checksum/decryption state, and station lookup status for older hardware.
- Modern 9000-series and later descriptors are centered on `iwl_rx_mpdu_desc_v1`, `iwl_rx_mpdu_desc_v3`, and `iwl_rx_mpdu_desc`. They carry MAC flags, AMSDU/L3/L4 checksum metadata, reorder/BA information, RSSI, rate, channel, TSF/GP2 timestamps, station/link identity, and HE/EHT/UHR PHY metadata.
- PHY interpretation is encoded through many bitfield enums, notably `iwl_rx_phy_he_data0..4`, `iwl_rx_phy_eht_data0..4`, `iwl_rx_phy_data5`, `iwl_rx_phy_common_data1`, and `iwl_rx_phy_info_type`.
- No-payload notifications use `iwl_rx_no_data` and `iwl_rx_no_data_ver_3` with RX error/NDP/unmatched MU/TB metadata and raw DSP RX vectors.
- Reorder and release path structures include `iwl_frame_release`, `iwl_bar_frame_release`, `iwl_ba_window_status_notif`, and associated masks such as `IWL_RX_REORDER_DATA_INVALID_BAID`.
- Queue and distribution commands are represented by `iwl_rss_config_cmd`, `iwl_rxq_sync_cmd`, `iwl_rxq_sync_notification`, `iwl_rfh_queue_data`, and `iwl_rfh_queue_config`.
- Sniffer support is represented by `iwl_rx_phy_air_sniffer_ntfy`, `iwl_sigs`, and modulation-specific signal structures for legacy, HT, VHT, HE, EHT, UHR, and UHR ELR formats.

## Control Flow

Receive flow implied by this ABI begins when firmware posts an RX notification with a descriptor version selected by hardware and firmware API capabilities. Driver code reads the descriptor, checks MAC status flags for CRC/decryption/checksum validity, extracts station/link/reorder data, then hands frame payload and metadata upward. If no payload exists, `iwl_rx_no_data*` describes failed, NDP, or unmatched PPDU receptions for monitor/statistics paths. Reorder control can arrive separately through frame-release or BAR-release notifications, while queue synchronization and RFH configuration commands coordinate multi-RX-queue delivery.

## Dependencies

The header relies on kernel integer and endian types such as `u8`, `__le16`, `__le32`, and `__le64`, plus common macros like `BIT()` and `offsetofend()`. It references rate encodings (`RATE_MCS_*`), PHY band definitions, MAC/link identifiers, and firmware command IDs defined elsewhere in the iwlwifi API set. It is otherwise self-contained and intentionally avoids including implementation headers.

## Integration Points

RX descriptors integrate with the transport RX path, MVM frame processing, mac80211 RX status population, checksum offload handling, reorder/BA state management, monitor/sniffer capture, RSS/RFH queue setup, and beacon filtering. The station ID, link ID, BAID, TID, and queue fields are join points with station management, TX aggregation, multi-link operation, and firmware queue configuration.

## Risks

The primary risk is ABI drift: most fields are packed firmware layouts with version-specific meanings. Misreading a descriptor version, endian field, bit mask, HE/EHT/UHR metadata word, or BAID/TID encoding can cause silent packet drops, wrong checksum/decryption reporting, reorder stalls, or incorrect radiotap/monitor metadata. Flexible and versioned structures also require strict length checks before dereference.

## Test and Build Signals

Build signals are compile-time coverage of all consumers that include `rx.h`, especially warnings for packed layout, undefined masks, and type-size changes. Runtime validation should cover normal RX, encrypted RX, checksum offload, A-MPDU reorder, monitor/sniffer capture, no-data notifications, RSS/RFH queue setup, and beacon-filter notifications across at least one legacy and one modern descriptor version.
