# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/mac.h

## Purpose
This header defines mt7615-family MAC descriptor layouts and DFS radar configuration structures. It provides bit masks and enums for RX descriptors, RX vectors, TX descriptors, TX status records, TX-free notifications, header formats, packet types, MCU port queues, PHY bandwidth encoding, rate encoding, and WTBL address calculation.

## Important APIs/Data Structures
RX definitions include `MT_RXD0_*` through `MT_RXD7_*` for packet length, type, checksum state, groups, BSSID, header translation, channel, security status, errors, WLAN index, frame control, QoS, sequence, and HT control. RX vector definitions `MT_RXV1_*` through `MT_RXV6_*` expose rate, mode, NSS, length, RSSI/RCPI, frequency offset, and noise-floor fields.

TX definitions include `enum tx_header_format`, `enum tx_pkt_type`, `enum tx_port_idx`, `enum tx_mcu_port_q_idx`, `enum tx_phy_bandwidth`, `MT_TXD0_*` through `MT_TXD8_*`, `MT_TX_RATE_*`, and TX status masks `MT_TXS0_*` through `MT_TXS6_*`. DFS structures are `struct mt7615_dfs_pulse`, `struct mt7615_dfs_pattern`, and `struct mt7615_dfs_radar_spec`.

The inline helper `mt7615_mac_wtbl_addr()` computes a WCID WTBL entry address from `MT_WTBL_BASE(dev)` and `MT_WTBL_ENTRY_SIZE`.

## Control Flow
This header has no runtime flow beyond the WTBL address helper. The masks and structures are consumed by `mac.c` and `mcu.c` while parsing RX/TX status, filling TX descriptors, loading beacon offload templates, and programming DFS radar thresholds.

## Dependencies
The header relies on bit macros such as `BIT()` and `GENMASK()` and on `struct mt7615_dev` plus WTBL register macros from the main driver headers. It assumes descriptor endianness conversion is handled by callers.

## Integration Points
`mac.c` is the primary consumer for RX/TX descriptor parsing and status conversion. `mcu.c` uses TXD layout when building beacon offload frames and DFS structures when sending radar threshold commands. Queue/DMA paths use packet type fields to separate normal RX, MCU events, TX status, and TX-free notifications.

## Risks
Descriptor masks are a hardware ABI. A wrong bitfield can corrupt RX status, cause wrong key/decryption handling, misqueue TX frames, or misreport rate-control feedback. The TXD size/layout differs between MMIO and USB paths, so users must select the proper descriptor length and fields. WTBL address calculation assumes WCID bounds are checked before use.

## Test/Build Signals
Build signals include successful compilation of descriptor users and no field-name mismatches. Runtime signals include correct packet-type dispatch, valid TXWI contents accepted by hardware/firmware, accurate TX status feedback, correct RSSI/rate/channel reporting, and DFS threshold requests matching firmware expectations.
