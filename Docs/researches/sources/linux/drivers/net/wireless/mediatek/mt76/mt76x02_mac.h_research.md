# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_mac.h

## Purpose
Shared MAC descriptor and station/VIF metadata header. It defines TX/RX descriptor layouts, cipher/rate bitfields, per-station state, and exported MAC helper prototypes.

## Important APIs/Data Structures
Important data structures are `struct mt76x02_tx_status`, `struct mt76x02_vif`, `struct mt76x02_sta`, `struct mt76x02_rxwi`, and `struct mt76x02_txwi`. It defines RXINFO/RXWI/TXWI masks, PHY bandwidth enum, VIF WCID mapping, packet ID fields, and `mt76x02_wait_for_mac`.

## Control Flow
No standalone runtime flow. The inline MAC wait loop polls `MAC_CSR0` until the device responds or removal/time-out occurs. Other definitions are consumed by TX preparation, RX parsing, key setup, beacon writing, and status handling.

## Dependencies
Depends on mt76 device bus accessors, mac80211 TX/RX types, bitfield macros, and kernel packed/aligned layout attributes.

## Integration Points
Included by the common header and therefore shared by USB, PCI, beacon, MAC, TX/RX, and register code. Descriptor layouts are the ABI between software skbs and hardware DMA/SRAM.

## Risks
Packed structure layout and bit definitions must match hardware. The wait loop can delay probe/reset paths up to several seconds, and incorrect WCID constants affect multicast/unicast mapping.

## Test/Build Signals
Build validation occurs across every descriptor consumer. Runtime evidence includes successful TXWI/RXWI parsing, probe wait success, correct WCID station lookup, and valid TX status reports.
