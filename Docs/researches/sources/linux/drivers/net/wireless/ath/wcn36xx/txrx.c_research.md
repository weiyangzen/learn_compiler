# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/txrx.c

## Purpose
`txrx.c` implements WCN36XX data-plane glue between DXE hardware descriptors and mac80211 skbs. It parses RX buffer descriptors into `ieee80211_rx_status`, reassembles chained A-MSDU frames, prepares TX buffer descriptors for data/management/control frames, starts aggregation, and converts firmware TX-rate stats into mac80211 `rate_info`.

## Important APIs and Data Structures
- `struct wcn36xx_rate` and `wcn36xx_rate_table` map firmware `rate_id` values to mac80211 bitrate/MCS/encoding/bandwidth fields.
- `ab_rx_ch_map` maps compact 5 GHz descriptor channel indexes to real 802.11 channels.
- RX helpers `get_rssi0()`, `get_snr()`, `wcn36xx_unchain_msdu()`, `__skb_queue_purge_irq()`, and `wcn36xx_update_survey()` support status extraction, A-MSDU reassembly, cleanup, and channel survey data.
- Public APIs are `wcn36xx_rx_skb()`, `wcn36xx_start_tx()`, and `wcn36xx_process_tx_rate()`.
- TX descriptor setup is split into `wcn36xx_set_tx_pdu()`, `wcn36xx_set_tx_data()`, `wcn36xx_set_tx_mgmt()`, and `wcn36xx_tx_start_ampdu()`.

## Control Flow
- `wcn36xx_rx_skb()` treats the start of each skb as `struct wcn36xx_rx_bd`, converts descriptor words with `buff_to_be()`, validates offsets/lengths, pulls the skb to the 802.11 frame, fills `ieee80211_rx_status`, updates survey data, handles beacon/probe response boottime, optionally reassembles chained A-MSDU fragments, and finally passes frames to `ieee80211_rx_irqsafe()`.
- A-MSDU fragments are queued on `wcn->amsdu` until the last segment arrives; incomplete or invalid chains are purged.
- `wcn36xx_start_tx()` determines data versus high-priority management/control path, broadcast/multicast state, and whether TX status is requested. It may stop mac80211 queues for single outstanding firmware TX ack support.
- Data TX chooses STA/BSS indexes and DPU descriptors based on interface mode and `sta_priv`; management TX uses self indexes. Both fill PDU offsets, queue IDs, encryption bypass flags, ack policy, and rate class before calling `wcn36xx_dxe_tx_frame()`.
- `wcn36xx_tx_start_ampdu()` starts BA negotiation after enough non-aggregated QoS data frames, except for voice AC.

## Dependencies
- Depends on descriptor layouts from `txrx.h`, core state from `wcn36xx.h`, and DXE transmission via `wcn36xx_dxe_tx_frame()`.
- Uses mac80211 helpers for frame type, QoS TID, RX status, BA session start, queue stop/wake, and RX delivery.
- Uses skb queue APIs, random seeding through SNR samples, spinlocks for survey updates, and current channel configuration macros from `wcn36xx.h`.

## Integration Points
- RX is called by the DXE receive path after hardware fills skbs.
- TX is called by the mac80211 transmit path after station and vif private state has been populated by SMD configuration.
- Survey data written here backs channel/noise reporting elsewhere in the driver.
- TX-rate conversion is used by `smd.c` stats response handling to populate `station_info`.

## Risks
- Descriptor offset validation is critical; bad firmware or DMA data can otherwise cause skb overrun or invalid pulls.
- `buff_to_be()` mutates descriptors in place and assumes 32-bit word layouts; any descriptor layout change must preserve that expectation.
- `get_vif_by_addr()` can return `NULL`, but TX setup dereferences the result in non-STA paths; unexpected source addresses can crash.
- Only one firmware TX ack is supported; queue stop/wake handling must remain balanced on all error and indication paths.
- Rate-table mismatches can report incorrect RX rates, especially around reserved 11ac indices and VHT/HT encoding distinctions.
- A-MSDU queue state is global to `wcn`, so malformed or interleaved chains can purge unrelated fragments.

## Test and Build Signals
- Build signals include mac80211 API signature changes, descriptor bitfield compilation, and missing constants such as `WCN36XX_PKT_SIZE`.
- Runtime RX tests should exercise normal frames, beacons, scan-learn frames, invalid descriptors, and chained A-MSDU fragments.
- Runtime TX tests should cover data, QoS data, nullfunc, broadcast/multicast, management, control, encrypted and no-encrypt frames, plus TX-status-requested frames.
- Aggregation behavior should be checked by observing BA session starts after the non-aggregate threshold.
