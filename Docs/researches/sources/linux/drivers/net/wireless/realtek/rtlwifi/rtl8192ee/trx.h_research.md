# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/trx.h

## Purpose
This header defines RTL8192EE descriptor sizes, descriptor bitfield accessors, PHY status layouts, packed descriptor structures, and exported TX/RX descriptor function prototypes. It is the low-level contract for `trx.c` and the rtlwifi PCI core.

## Important APIs and Data Structures
- TX descriptor setters program packet size, offsets, ownership, queue selection, MAC ID, rate ID, security type, AMPDU options, RTS/CTS controls, data bandwidth, sequence, buffer addresses, and next-descriptor addresses.
- Early-mode setters program the compact 8-byte early-mode header used for aggregated packets.
- TX buffer descriptor helpers set per-segment lengths, AMSDU flags, DMA low/high addresses, page-size block count, and ownership.
- RX buffer/status helpers set prepared RX buffers and read packet length, CRC/ICV, driver info size, PHY status, software-decrypt bit, MAC ID, aggregation, wake-pattern matches, timestamp, and TX report MACID bitmaps.
- `struct phy_status_rpt`, `struct rx_fwinfo`, `struct tx_desc`, and `struct rx_desc` document the hardware layout expected by `trx.c`.

## Control Flow
The header has no independent runtime control flow. The inline functions are invoked by descriptor preparation, parsing, and ring management routines in `trx.c`.

## Dependencies
It depends on Linux endian and bitfield helpers available through the including translation units. It assumes little-endian layout for PHY status bitfields via `IS_LITTLE_ENDIAN`.

## Integration Points
`trx.c` includes this header directly. `sw.c` exposes `trx.c` functions through HAL operations, making these bitfield definitions part of the driver's runtime ABI with hardware DMA descriptors.

## Risks
Bit positions are hardware ABI. Any mismatch can corrupt DMA descriptors, lose packets, or cause ownership handoff failures. The packed C bitfield structs are descriptive but less portable than the explicit inline accessors; callers should prefer the accessors for actual descriptor manipulation. The next descriptor setter writes to `pdesc + 12`, while the comment labels "Dword 11", so reviewers should treat descriptor dword numbering carefully.

## Test and Build Signals
Compilation catches missing helper definitions such as `GENMASK`, `BIT`, and endian helpers. Runtime validation includes successful TX/RX DMA, stable descriptor recycling, correct wake packet reporting, valid PHY RSSI/EVM interpretation, and correct operation with both 32-bit and configured 64-bit DMA addresses.
