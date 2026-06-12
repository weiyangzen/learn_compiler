# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/trx.h

## Purpose
This header defines the RTL8723AE PCI transmit and receive descriptor contract. It supplies descriptor sizes, bitfield setters/getters for little-endian hardware words, packed C layouts for TX/RX descriptors and RX PHY status, and the public TRX function prototypes used by the rtlwifi PCI datapath.

## Important APIs/data structures
- Descriptor constants include `TX_DESC_SIZE`, `RX_DESC_SIZE`, `RX_DRV_INFO_SIZE_UNIT`, `TX_DESC_NEXT_DESC_OFFSET`, and aggregation/header lengths.
- Inline setters such as `set_tx_desc_pkt_size`, `set_tx_desc_own`, `set_tx_desc_queue_sel`, `set_tx_desc_tx_rate`, and `set_tx_desc_tx_buffer_address` encode TX ownership, queue, rate, aggregation, RTS/CTS, sequence, and DMA address fields.
- Inline RX readers such as `get_rx_desc_pkt_len`, `get_rx_desc_crc32`, `get_rx_desc_physt`, `get_rx_desc_rxmcs`, `get_rx_desc_bw`, and `get_rx_desc_tsfl` decode receive status, rate, bandwidth, and timestamp fields.
- `struct tx_desc_8723e` and `struct rx_desc_8723e` document the hardware descriptor layout as packed bitfields; `struct rx_fwinfo_8723e` describes PHY metadata delivered after an RX descriptor.
- Exported prototypes connect this header to the implementation: `rtl8723e_tx_fill_desc`, `rtl8723e_rx_query_desc`, `rtl8723e_set_desc`, `rtl8723e_get_desc`, `rtl8723e_is_tx_desc_closed`, `rtl8723e_tx_polling`, and `rtl8723e_tx_fill_cmddesc`.

## Control flow
The header itself has no runtime control loop. Runtime callers allocate/clear descriptors, fill individual fields through inline helpers, set OWN to hand TX descriptors to hardware, and later query OWN or status fields. RX code reads descriptor words, derives packet metadata, and returns buffers to hardware with `set_rx_desc_own`/`set_rx_desc_eor`.

## Dependencies
The helpers depend on Linux bit helpers (`BIT`, `GENMASK`), little-endian accessors (`le32_get_bits`, `le32p_replace_bits`, `cpu_to_le32`, `le32_to_cpu`), and `memset`. The prototypes depend on mac80211 and rtlwifi types including `struct ieee80211_hw`, `struct ieee80211_hdr`, `struct ieee80211_tx_info`, `struct ieee80211_sta`, `struct sk_buff`, `struct rtl_tcb_desc`, and `struct rtl_stats`.

## Integration points
This is the boundary between the rtl8723ae software TX/RX implementation and PCI hardware descriptor rings. The `rtl_pci` ring management code uses `clear_pci_tx_desc_content`, address setters, and OWN bits. mac80211-facing RX/TX paths rely on the query/fill prototypes to translate between `sk_buff`/`ieee80211_rx_status` and hardware descriptors.

## Risks
The packed bitfield structs are documentation-like and compiler-layout-sensitive, so the inline little-endian helpers are the safer operational interface. Any incorrect bit mask, descriptor offset, or endian conversion can corrupt DMA ownership, queue routing, rate control, or RX status. `clear_pci_tx_desc_content` deliberately clears only the first `TX_DESC_NEXT_DESC_OFFSET` bytes for large descriptors, so callers must understand which tail fields should survive.

## Test/build signals
This header is validated mainly by building the rtl8723ae driver and exercising TX/RX paths on PCI hardware. Useful signals include successful compilation of descriptor callers, absence of sparse/endian warnings around `__le32`, stable association/traffic, correct RX rate reporting, and no DMA mapping/ownership stalls.
