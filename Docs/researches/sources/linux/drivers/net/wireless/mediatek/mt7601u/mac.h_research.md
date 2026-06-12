# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/mac.h

## Purpose
This header defines MT7601U MAC descriptor structures, RX/TX info bit masks, PHY type enums, and MAC helper prototypes.

## Important APIs/Data Structures
Key structures are `struct mt76_tx_status`, `struct mt7601u_rxwi`, and `struct mt76_txwi`. It defines RXINFO bits, RXWI control/rate/gain fields, TXWI flags/rate/ACK/length/control fields, `enum mt76_phy_type`, `enum mt76_phy_bandwidth`, and prototypes for RX processing, key setup, rate setup, TX status, and MAC address programming.

## Control Flow
The header contains no executable flow. It defines the packed layouts and masks that `mac.c`, DMA code, and TX code use to translate hardware descriptors.

## Dependencies
It depends on kernel integer/endian types, bit macros, and declarations from included MT7601U headers in consuming files.

## Integration Points
DMA RX interprets `struct mt7601u_rxwi`; TX descriptor generation and status reporting use TXWI/rate fields; mac80211 callbacks use the declared helper functions.

## Risks
Packed hardware structure layout must match device DMA output. Field mask mistakes can corrupt rate, length, encryption, RSSI, or WCID interpretation.

## Test/Build Signals
Runtime validation includes correct RX frame lengths, RSSI/rate display, hardware encryption, TX status reporting, and absence of "RXWI zero fields" or malformed frame errors.
