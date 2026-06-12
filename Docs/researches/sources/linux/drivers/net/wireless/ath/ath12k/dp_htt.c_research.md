# Research: sources/linux/drivers/net/wireless/ath/ath12k/dp_htt.c

## Purpose

`dp_htt.c` implements the ath12k HTT control/data-message path over HTC for datapath configuration and firmware event handling. It connects to the HTT HTC service, parses target-to-host messages, updates PPDU/per-peer TX stats, handles peer map/unmap and MLO timestamp events, and sends host-to-target commands for ring setup, version negotiation, PPDU stats, extended stats, and monitor filters.

## Important APIs/Data Structures

- `ath12k_dp_htt_connect()` connects to `ATH12K_HTC_SVC_ID_HTT_DATA_MSG` and installs TX complete and RX complete callbacks.
- `ath12k_dp_htt_htc_t2h_msg_handler()` dispatches HTT target-to-host messages by `enum htt_t2h_msg_type`.
- `ath12k_dp_htt_tlv_iter()` is a generic HTT TLV iterator with length validation.
- `ath12k_htt_tlv_ppdu_stats_parse()` parses PPDU stats TLVs into `struct htt_ppdu_stats_info`.
- `ath12k_update_per_peer_tx_stats()` converts HTT user rate/completion/BA TLVs into `struct rate_info`, retry counters, TX duration, and `ath12k_per_peer_tx_stats`.
- `ath12k_dp_tx_htt_srng_setup()` sends firmware an SRNG setup command derived from HAL SRNG parameters.
- `ath12k_dp_tx_htt_h2t_ver_req_msg()` negotiates HTT version and TCL metadata version.
- `ath12k_dp_tx_htt_h2t_ppdu_stats_req()` enables PPDU stats masks per RXDMA/pdev.
- `ath12k_dp_tx_htt_h2t_ext_stats_req()` sends debugfs extended-stats requests with config params and cookie.
- `ath12k_dp_tx_htt_rx_filter_setup()` and `ath12k_dp_tx_htt_tx_filter_setup()` program RX/TX monitor ring TLV filters.
- `ath12k_dp_tx_htt_monitor_mode_ring_config()` and `ath12k_dp_tx_htt_rx_monitor_mode_ring_config()` apply monitor-mode filter presets.

## Control Flow

HTT setup begins with `ath12k_dp_htt_connect()`, which records the HTC endpoint ID in `dp->eid`. Version negotiation sends a version request, waits for `htt_tgt_version_received`, and rejects unsupported major versions.

Inbound messages enter `ath12k_dp_htt_htc_t2h_msg_handler()`. Version confirmations update `dp->htt_tgt_ver_*`; peer map variants decode vdev, peer id, MAC, AST hash, and hardware peer id before calling datapath peer map handlers; peer unmap messages call the unmap handler; PPDU stats messages go to `ath12k_htt_pull_ppdu_stats()`; extended stats confirmations go to debugfs; MLO timestamp offsets update pdev timestamp fields under `ar->data_lock`. The skb is always freed at the end.

PPDU stats parsing validates payload length, resolves the pdev under RCU, stores TLVs in a bounded per-pdev PPDU list, and updates per-peer stats when old descriptors are evicted. Rate conversion handles legacy, HT, VHT, HE, and EHT rate formats, including RU allocation for OFDMA cases. Delay-BA and BAR handling preserves user-rate TLVs across related PPDU records.

Outbound commands allocate HTC SKBs, fill packed HTT command structs with little-endian bitfields, and send through `ath12k_htc_send()`. Error paths free unsent SKBs.

## Dependencies

- Includes `core.h`, `peer.h`, `htc.h`, `dp_htt.h`, `debugfs_htt_stats.h`, and `debugfs.h`.
- Uses datapath peer lookup/map/unmap, pdev RCU lookup, mac rate conversion helpers, HAL SRNG parameter access, HTC allocation/send APIs, and debugfs monitor filter helpers.
- Depends on packed message and bitfield definitions from `dp_htt.h` and extended-stats definitions from `debugfs_htt_stats.h`.

## Integration Points

- Receives HTT messages through the HTC endpoint configured in `ath12k_dp_htt_connect()`.
- Updates datapath peer state read by mac80211 stats and debugfs station stats.
- Sends SRNG and filter setup commands after rings are allocated by `dp.c`/RX monitor setup.
- Routes extended-stats confirmations to `ath12k_debugfs_htt_ext_stats_handler()`.
- MLO timestamp events integrate with pdev timestamp state used by multi-link operation.

## Risks

- TLV parsing must reject truncated payloads; incorrect length handling can overrun SKB data. The iterator validates header and value lengths, but individual parsers must also validate struct sizes.
- `ath12k_get_ppdu_user_index()` iterates only to `HTT_PPDU_STATS_MAX_USERS - 1`, which intentionally or accidentally reserves the last slot; changes need care.
- Rate conversion subtracts 2 from HTT bandwidth encoding. Unexpected firmware values can underflow before conversion.
- Monitor filter setup differs by `rxdma1_enable`, `rx_mac_buf_ring`, and reset state; incorrect ring type/id mapping can configure the wrong firmware ring.
- Version negotiation blocks on a completion and returns timeout or unsupported-version errors that prevent datapath operation.

## Test/Build Signals

- Build signals include matching packed command layouts from `dp_htt.h`, exported symbols for RX filter setup and T2H handler, and availability of mac rate conversion helpers.
- Runtime signals include successful HTT connect/version request, valid peer map/unmap events during association, PPDU stats updating `last_txrate`, and successful monitor mode filter setup.
- Error logs to watch include HTT TLV parse failures, unexpected PPDU payload sizes, invalid pdev ids, version timeout, unsupported HTT major version, and failed HTC sends.
