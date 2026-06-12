# Research: sources/linux/drivers/net/wireless/ath/ath10k/rx_desc.h

## Purpose
Defines ath10k receive descriptor layouts and bit fields shared by host driver, HTT RX code, tracing, and firmware-facing parsing. The file is an ABI map for hardware-produced RX metadata rather than executable logic.

## Important APIs/Data Structures
Key structures include `rx_attention`, `rx_frag_info`, `rx_mpdu_start`, `rx_mpdu_end`, `rx_msdu_start`, `rx_msdu_end`, `rx_ppdu_start`, `rx_ppdu_end`, `rx_pkt_end`, `rx_location_info`, `rx_phy_ppdu_end`, `fw_rx_desc_base`, and `fw_rx_desc_hl`. Versioned unions distinguish legacy/QCA988x/QCA6174/QCA99x0/QCA9984 layouts from WCN3990-oriented layouts. Important enums describe attention flags, MPDU encryption type, MSDU decap format, and PHY PPDU error flags.

## Control Flow
There is no runtime control flow. Consumers read little-endian packed fields and apply the `*_MASK`, `*_LSB`, and `BIT()` definitions to derive packet status, peer indexes, security PN data, decapsulation format, RSSI, PHY errors, timing/location data, and firmware RX routing hints.

## Dependencies
The header depends only on Linux bit operations and fixed-width little-endian kernel types. It assumes consumers use kernel helpers such as `le32_to_cpu`, bitfield extraction, and packed-struct-safe access patterns.

## Integration Points
HTT RX, monitor/radiotap generation, spectral/PHY-error handling, debug trace dumping, firmware crash analysis, and hardware-specific RX ops integrate through these structures. The high-latency firmware descriptor fields support HL devices where firmware performs more RX classification before host delivery.

## Risks
The primary risk is ABI drift: descriptor sizes, packing, and bit meanings must match the target firmware/hardware generation. Incorrect union selection can corrupt RSSI, PN, decap, or PHY-error interpretation. Packed little-endian fields also make unaligned direct arithmetic unsafe without conversion. Some comments document uncertain flags and hardware behavior, so changes need hardware validation.

## Test/Build Signals
Build coverage comes from ath10k modules that include this header under different hardware configs. Runtime signals include sane RX delivery, checksum/error classification, monitor metadata, trace `ath10k_htt_rx_desc`, and absence of warnings from descriptor consumers when receiving normal, aggregate, encrypted, and PHY-error traffic.
