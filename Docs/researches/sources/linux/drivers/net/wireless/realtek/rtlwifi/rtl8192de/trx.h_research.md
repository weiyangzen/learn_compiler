# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/trx.h

## Purpose
`trx.h` defines RTL8192DE transmit and receive descriptor sizes, the PCI descriptor clear helper, the RTL8192DE TX descriptor layout, and prototypes for TX descriptor operations implemented in `trx.c`.

## Important APIs and Data Structures
Key constants are `TX_DESC_SIZE`, `TX_DESC_AGGR_SUBFRAME_SIZE`, `RX_DESC_SIZE`, `TX_DESC_NEXT_DESC_OFFSET`, `USB_HWDESC_HEADER_LEN`, and `CRCLENGTH`. `clear_pci_tx_desc_content()` zeros only the descriptor prefix up to `TX_DESC_NEXT_DESC_OFFSET`. `struct tx_desc_92d` models the hardware TX descriptor as bitfields for packet size, ownership, queue selection, rates, security, aggregation, bandwidth, retry limits, buffer addresses, and next descriptor addresses. Public functions cover data descriptor fill, command descriptor fill, TX descriptor closure checks, and TX polling.

## Control Flow
The header itself only provides the inline clear helper. `trx.c` uses the structure and constants while constructing descriptors, and the rtlwifi ops table calls the declared functions through `sw.c`.

## Dependencies
The header uses kernel integer types, `__le32`, `memset`, and `min_t`; includers must already provide the needed Linux definitions. The prototypes use mac80211, skb, and rtlwifi data structures.

## Integration Points
`trx.c` includes this header for descriptor layout and prototypes. `sw.c` references the functions in `rtl_hal_ops`. Shared descriptor setter/getter macros operate on the same memory layout represented here.

## Risks
The bitfield structure is documentation and layout-sensitive. C bitfield layout is compiler- and endian-sensitive, so actual descriptor access relies primarily on macros rather than taking this struct as a portable packed ABI. Changing sizes or clear length can corrupt ring descriptors or leave stale hardware-owned fields.

## Test and Build Signals
Build signals include type availability and prototype consistency. Runtime signals are correct TX descriptor DMA operation, cleared OWN bits after completion, and no queue stalls caused by malformed descriptors.
