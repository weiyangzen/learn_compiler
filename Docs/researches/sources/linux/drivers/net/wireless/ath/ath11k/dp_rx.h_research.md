# Research: sources/linux/drivers/net/wireless/ath/ath11k/dp_rx.h

## Purpose

`dp_rx.h` is the public receive-side Data Path interface for the ath11k driver. It exposes RX buffer management, REO/TID lifecycle, HTT target-to-host message parsing, normal/error/monitor RX processing, packet logging, fragment setup, and RX crypto length helpers to the rest of the driver.

## Important APIs/Data Structures

- `DP_MAX_NWIFI_HDR_LEN` sizes temporary native-WiFi header reconstruction buffers.
- `DP_RX_MPDU_ERR_*` defines normalized MPDU error bits used by the RX implementation to translate hardware attention status into mac80211 RX flags.
- `enum dp_rx_decap_type` names the decapsulation formats the RX path handles: raw 802.11, native WiFi, Ethernet II/DIX, and 802.3.
- `struct ath11k_dp_amsdu_subframe_hdr` and `struct ath11k_dp_rfc1042_hdr` model headers used when reconstructing 802.11 frames from A-MSDU/Ethernet decap formats.
- Peer/TID APIs include `ath11k_peer_rx_tid_setup()`, `ath11k_peer_rx_tid_delete()`, `ath11k_peer_rx_tid_cleanup()`, `ath11k_dp_rx_ampdu_start()`, `ath11k_dp_rx_ampdu_stop()`, and `ath11k_dp_peer_rx_pn_replay_config()`.
- Ring/NAPI APIs include `ath11k_dp_process_rx()`, `ath11k_dp_process_rx_err()`, `ath11k_dp_rx_process_wbm_err()`, `ath11k_dp_process_rxdma_err()`, `ath11k_dp_process_reo_status()`, and monitor variants.

## Control Flow

This header splits receive flow into setup, data processing, error processing, and teardown. Allocation entry points create pdev RX rings and replenish buffers. Runtime NAPI code calls the process functions for REO destination, REO exception, WBM release error, RXDMA error, monitor status, and full monitor rings. Peer setup calls configure REO queue descriptors before aggregated traffic is routed to host memory, while cleanup calls remove descriptors and flush fragment queues.

## Dependencies

The header includes `core.h`, `rx_desc.h`, and `debug.h`, so callers see ath11k core types, RX descriptor types, and debug helpers. Its signatures depend on mac80211 types such as `ieee80211_ampdu_params`, `ieee80211_key_conf`, `napi_struct`, `sk_buff`, and HAL enums such as `hal_encrypt_type`, `hal_pn_type`, and `hal_rx_buf_return_buf_manager`.

## Integration Points

`dp_rx.h` is consumed by files that initialize pdev data paths, manage peers, react to mac80211 AMPDU/key operations, and service interrupt/NAPI work. It also couples RX with TX because REO commands are sent through TX-side HTT/HAL command paths, and with firmware because HTT target-to-host messages drive peer map, stats, and packet-log handling.

## Risks

The API surface is hardware-stateful and lock-sensitive. Incorrect caller ordering can leak DMA buffers, leave REO queue descriptors active, race peer cleanup against NAPI delivery, or misconfigure PN replay offload. The decap enum and error bits must match the implementation and hardware descriptors; drift can corrupt delivered frame format or security flags.

## Test/Build Signals

Compile coverage should catch type/signature drift against `dp_rx.c` and callers. Runtime confidence comes from RX association traffic, AMPDU start/stop, key install/remove, monitor mode, pktlog, and induced RX error paths. Useful signals include absence of invalid buffer-id warnings, stable RX throughput, no skb/DMA leak reports, and correct mac80211 RX status flags for encrypted and monitor frames.
