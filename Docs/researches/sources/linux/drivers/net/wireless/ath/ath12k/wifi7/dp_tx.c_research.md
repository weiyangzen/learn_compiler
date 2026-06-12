# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/dp_tx.c

## Purpose
This file implements Wi-Fi 7 TX datapath submission, TCL descriptor setup, extended MSDU metadata handling, WBM/TQM/FW completion processing, mac80211 TX status reporting, and vdev bank configuration.

## Important APIs and Data Structures
- `ath12k_wifi7_dp_tx()` maps and submits an skb to a TCL data ring.
- `ath12k_wifi7_dp_tx_completion_handler()` drains TX completion status rings.
- `ath12k_wifi7_dp_tx_get_vdev_bank_config()` builds per-vdev TX bank configuration bits.
- `ath12k_wifi7_hal_tx_cmd_ext_desc_setup()` fills extended MSDU descriptors.
- `ath12k_wifi7_dp_prepare_htt_metadata()` reserves and initializes HTT metadata.
- Completion helpers process `struct hal_tx_status`, `struct ath12k_tx_desc_params`, HTT WBM completion data, and mac80211 `ieee80211_tx_status`.

## Control Flow
TX submission rejects crash flush and unsupported non-data software-encap frames, selects a pool/ring, assigns a TX descriptor, fills HAL TX info from the link vif, decides whether extended descriptors or HTT metadata are needed, handles checksum offload flags, validates encap type, optionally aligns payload for IOVA constraints, DMA maps the skb and extension descriptor, writes a TCL descriptor, and updates pending counters. If a TCL ring is full, it retries other rings not already attempted; failure unwinds DMA mappings, frees descriptors, and increments dropped stats.

Completion handling first copies hardware completion descriptors into a software FIFO under the SRNG lock, then processes them without holding the ring lock. It resolves TX descriptors through hardware or software cookie conversion, releases descriptor ownership early, distinguishes firmware HTT completions from TQM completions, updates counters, unmaps DMA, frees extension skbs, updates vif stats, derives ack status and rate information, finds peers by peer id, and reports status through mac80211.

## Dependencies
The file depends on common TX descriptor pools, HAL TX descriptor formats, Wi-Fi 7 HAL definitions, peer lookup, mac80211 skb control blocks, DMA mapping APIs, rate conversion helpers, and hardware params for ring selection and IOVA masks.

## Integration Points
`dp.c` calls `ath12k_wifi7_dp_tx_completion_handler()` from SRNG service. Common mac80211 TX paths call `ath12k_wifi7_dp_tx()` through architecture-specific transmit hooks. Vdev setup calls the bank config helper through `ath12k_dp_arch_ops`.

## Risks
TX submission has many unwind labels; mismatched DMA unmap or descriptor release can leak buffers or double free. Ring retry must avoid infinite loops through `ring_map`. Completion status FIFO overflow currently logs and leaves some descriptors for later TODO handling. Peer lookup failure drops status reporting and frees the skb. Rate reporting relies partly on last known peer TX rate because completion data lacks all fields.

## Test and Build Signals
Exercise TX across Ethernet, native Wi-Fi, raw mode, multicast GSN reinjection, software crypto/raw, checksum offload, IOVA alignment, ring-full retry, firmware HTT completions, TQM ack/no-ack/drop completions, and peer-missing status paths. Build signals include HAL bitfield compatibility and mac80211 status API compatibility.
