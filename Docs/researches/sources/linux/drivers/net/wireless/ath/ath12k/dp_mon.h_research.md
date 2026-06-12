# Research: sources/linux/drivers/net/wireless/ath/ath12k/dp_mon.h

## Purpose
`dp_mon.h` defines the monitor datapath interface shared between RX setup, monitor processing, peer statistics, and mac80211 delivery. It exposes the structures and helpers needed to replenish monitor rings, parse monitor buffers, merge monitored MSDUs, and build radiotap-aware RX status.

## Important APIs/data structures
Important constants include `ATH12K_MON_RX_DOT11_OFFSET`, `ATH12K_MON_RX_PKT_OFFSET`, and LE decode/encode helper macros. Enums describe monitor direction, TX PPDU info type, TX monitor TLV status, and medium protection type. `struct dp_mon_packet_info` carries monitor buffer cookie, DMA length, continuation, and truncation flags. `struct dp_mon_tx_ppdu_info` tracks PPDU ID, user count, RX status, and TX monitor MPDU list state.

## Control flow
This header does not implement flow directly, but it defines the call boundary: allocation/refill helpers supply RXMON buffers, status parsing appends buffers into monitor MPDUs, merge and radiotap helpers convert hardware output into skb data plus `ieee80211_rx_status`, and delivery hands frames to mac80211.

## Dependencies
It includes `core.h` and relies on ath12k base/pdev datapath types, `struct dp_rxdma_mon_ring`, `struct ath12k_mon_data`, `struct dp_mon_mpdu`, `struct hal_rx_mon_ppdu_info`, skb, NAPI, and mac80211 RX status types.

## Integration points
`dp_rx.c` uses monitor attach and refill paths. `dp_mon.c` implements the declarations. Peer stats update APIs integrate with `dp_peer.h` state, while radiotap and delivery integrate with mac80211 monitor semantics.

## Risks
The API mixes RX monitor, TX monitor, and peer-stat concerns, so structure changes can ripple across several datapath paths. The macros assume correct little-endian field masks. Function prototypes expose raw skb ownership boundaries; callers must know whether buffers are consumed, chained, or replenished.

## Test/build signals
Compilation verifies that monitor data structures remain synchronized with implementation files. Runtime validation should include monitor mode capture, PPDU ID wrap behavior, radiotap decoding, and peer RX statistics under SU and MU/OFDMA traffic.
