# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/def.h

## Purpose
This header defines RTL8192SE queue IDs, descriptor sizes, TX/RX descriptor bitfield helpers, firmware command enums, RF/IC enums, and RX PHY status structures. It is the shared low-level definition file for the 8192SE TX/RX, firmware, PHY, and dynamic-management code.

## Important APIs and Data Structures
- Queue constants such as `RX_MPDU_QUEUE`, `RX_CMD_QUEUE`, `QSLT_*`, and descriptor sizes `TX_DESC_SIZE_RTL8192S`, `TX_CMDDESC_SIZE_RTL8192S`, `RX_STATUS_DESC_SIZE`.
- TX descriptor setters for packet size, offset, ownership, MAC ID, queue, security, aggregation, sequence, RTS/CTS/rate fields, buffer address, and next descriptor address.
- RX descriptor readers for length, CRC/ICV, driver info size, shift, PHY status, SW decrypt, ownership, aggregation, rate, HT/short preamble/bandwidth, timestamp, and buffer address.
- `enum rf_optype`, `enum ic_inferiority`, and `enum fwcmd_iotype` model RF access mode, chip class, and firmware command IO actions.
- `struct rx_fwinfo` and `struct phy_sts_cck_8192s_t` describe PHY status payloads following RX descriptors.

## Control Flow
The header contributes inline helper execution wherever descriptors are filled or parsed. The helpers perform endian-safe bit replacement or extraction against little-endian descriptor dwords.

## Dependencies
It relies on Linux bit helpers, endian helpers, and descriptor/rate constants provided by includers. `dm.c`, `fw.c`, `hw.c`, and `phy.c` use its enums and command IDs.

## Integration Points
Firmware command IDs from this header are consumed by `dm.c` and `phy.c`. Descriptor helpers are part of the contract with the unlisted 8192SE TRX implementation. PHY status structures are consumed by RX processing code outside this subset.

## Risks
The descriptor helpers encode hardware ABI bit positions. Any mismatch with hardware or TRX code can break DMA. Firmware command enum values must match firmware expectations; incompatible command IDs can silently disable DIG, RA, power tracking, LPS, or scan pause/resume behavior.

## Test and Build Signals
Build signals are successful compilation of all files including the header. Runtime signals include valid TX/RX descriptors, successful firmware command handling through `WFM5` or command maps, correct PHY status decoding, and stable queue selection for data, management, beacon, and command traffic.
