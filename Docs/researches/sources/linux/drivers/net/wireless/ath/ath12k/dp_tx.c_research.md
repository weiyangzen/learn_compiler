# Research: sources/linux/drivers/net/wireless/ath/ath12k/dp_tx.c

## Purpose
`dp_tx.c` provides common ath12k TX datapath helpers for encapsulation selection, QoS/native-wifi header adjustment, TID extraction, cipher-to-HAL encryption mapping, TX descriptor pool management, metadata tailroom allocation, payload IOVA alignment, and freeing transmitted buffers.

## Important APIs/data structures
Exports include `ath12k_dp_tx_get_encap_type()`, `ath12k_dp_tx_encap_nwifi()`, `ath12k_dp_tx_get_tid()`, `ath12k_dp_tx_get_encrypt_type()`, `ath12k_dp_tx_assign_buffer()`, `ath12k_dp_tx_release_txbuf()`, `ath12k_dp_metadata_align_skb()`, `ath12k_dp_tx_align_payload()`, and `ath12k_dp_tx_free_txbuf()`. It uses `struct ath12k_tx_desc_info`, `struct ath12k_tx_desc_params`, skb control blocks, TX descriptor lists, and per-pdev pending counters.

## Control flow
Encapsulation is selected from raw-mode device flags, mac80211 hardware 802.11 encap flag, or native-wifi default. Native-wifi TX strips QoS control from data QoS frames and rewrites frame control. Descriptor allocation moves entries from free to used lists under pool locks; release moves them back. Freeing unmaps skb DMA, optionally unmaps/frees an extension descriptor, frees the TX skb through mac80211, and wakes the pdev wait queue when pending TX reaches zero.

## Dependencies
The file includes `core.h`, `dp_tx.h`, `debug.h`, `debugfs.h`, `hw.h`, `peer.h`, and `mac.h`. It depends on mac80211 skb control, WLAN cipher constants, HAL TCL encapsulation/encryption enums, DMA APIs, skb headroom/tailroom helpers, spinlocks, atomics, and RCU guards.

## Integration points
MAC/key code consumes `ath12k_dp_tx_get_encrypt_type()` to program security types. TX submission code uses descriptor assignment, metadata alignment, payload alignment, and free helpers. RX code includes this header for shared encryption type helpers and HTT setup dependencies.

## Risks
IOVA alignment rewrites skb layout and may allocate a replacement skb, so callers must use the returned pointer. Native-wifi QoS stripping assumes enough linear header data. Descriptor pool handling is per `pool_id`; incorrect IDs corrupt lists. Free path depends on `mac_id` mapping to pdev and valid extension descriptor metadata.

## Test/build signals
Signals include successful TX in raw, native-wifi, and Ethernet encap modes; no DMA mapping leaks on completion/error; correct TID assignment for QoS and non-QoS frames; and TX empty waits completing after pending frames drain.
