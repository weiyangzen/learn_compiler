# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/trx.h

## Purpose
This header defines the RTL8192CE PCIe TX/RX descriptor contract. It provides descriptor sizes, inline bitfield accessors, packed hardware descriptor layouts, PHY-status payload layout, and prototypes for the PCIe TRX implementation.

## Important APIs/Data Structures
Key constants include `TX_DESC_SIZE`, `RX_DESC_SIZE`, `RX_DRV_INFO_SIZE_UNIT`, `TX_DESC_NEXT_DESC_OFFSET`, and `USB_HWDESC_HEADER_LEN`. Inline setters/getters cover packet length, ownership, queue selection, rate ID, security type, AMPDU density, sequence, RTS/CTS controls, bandwidth, buffer address, RX error flags, PHY status, RX rate, timestamp, and EOR. Core structures are `struct rx_fwinfo_92c`, `struct tx_desc_92c`, and `struct rx_desc_92c`.

## Control Flow
The header has no standalone runtime flow. Its inline helpers are invoked while RX rings are recycled, RX descriptors are decoded, TX descriptors are cleared and populated, ownership is returned to hardware, and TX polling is triggered.

## Dependencies
The accessors depend on Linux endian and bitfield helpers such as `le32p_replace_bits`, `le32_get_bits`, `GENMASK`, and `BIT`. The prototypes depend on mac80211 types, skb types, `rtl_stats`, and `rtl_tcb_desc` supplied by rtlwifi headers included by users.

## Integration Points
`rtl8192ce/trx.c` is the main implementation consumer. PCI ring management uses the descriptor accessor prototypes to set RX buffer addresses, set ownership, query TX closure, and poll hardware queues.

## Risks
Packed C bitfields are descriptive but not the safest hardware ABI boundary; the inline endian helpers are the authoritative access path. Any change to bit masks, offsets, or descriptor sizes can break DMA interaction. `clear_pci_tx_desc_content` clears only up to `TX_DESC_NEXT_DESC_OFFSET`, preserving next-descriptor linkage.

## Test/Build Signals
Compile tests should catch prototype drift with the HAL ops. Runtime validation should exercise descriptor ownership handoff, RX recycling, TX DMA address programming, encrypted TX/RX, HT40 RX flags, and TSF timestamp propagation.
