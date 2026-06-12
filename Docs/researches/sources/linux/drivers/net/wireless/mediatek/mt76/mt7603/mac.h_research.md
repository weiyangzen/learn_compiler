# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/mac.h

## Purpose
This header defines MT7603 RX descriptor, RX vector, TX descriptor, TX rate, and TX status bit fields used by the MAC and DMA data paths.

## Important APIs/Data Structures
- `enum rx_pkt_type` classifies RX DMA packets as TX status, RX vector, normal data, MCU event, loopback/retrieve, and other hardware types.
- `MT_RXD*` macros decode normal RX descriptor words, including packet length, groups, BSSID, header format, security status, errors, TID, and WCID.
- `MT_RXV*` macros decode PHY RX vector fields for rate, bandwidth, RSSI, noise, SNR, and validity.
- `enum mt7603_tx_header_format` and `MT_TXD*` macros define the eight-word TX descriptor.
- `MT_TXS*` macros decode TX status reports for retries, ACK/errors, WCID, PID, final rate, and AMPDU state.

## Control Flow
There is no executable flow. `dma.c` reads `MT_RXD0_PKT_TYPE` to dispatch SKBs, while `mac.c` uses these masks to parse RX metadata, write TXWI descriptors, program rates, and interpret TX status.

## Dependencies
The header depends on Linux bitfield macros and shared mt76 PHY type/cipher definitions through includers. It must match MT7603 hardware descriptor layout.

## Integration Points
It is included by `dma.c`, `init.c`, `main.c`, and `mac.c`. The masks form the contract between hardware DMA descriptors and mac80211-facing status/queue handling.

## Risks
Any incorrect bit definition causes corrupted RX status, wrong queue selection, broken encryption metadata, or invalid TX status reporting. Because descriptor words are read from device DMA memory, parsing code must continue to validate lengths around optional groups.

## Test/Build Signals
Runtime signals include correct packet type routing, sane RX rate/RSSI/frequency values, working TX descriptors across data/management/beacon queues, accurate ACK/retry status, and no descriptor parse rejects under normal traffic.
