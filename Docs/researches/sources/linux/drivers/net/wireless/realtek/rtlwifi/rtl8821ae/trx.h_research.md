# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/trx.h

## Purpose
`trx.h` defines the RTL8821AE hardware descriptor format and bitfield accessors used by `trx.c`. It provides TX/RX descriptor sizes, packed descriptor layouts, PHY status layouts, early-mode helpers, rate classification, and public TRX function declarations.

## Important APIs/data structures
- Descriptor size constants:
  - `TX_DESC_SIZE`, `TX_DESC_AGGR_SUBFRAME_SIZE`
  - `RX_DESC_SIZE`, `RX_DRV_INFO_SIZE_UNIT`
  - `TX_DESC_NEXT_DESC_OFFSET`, `USB_HWDESC_HEADER_LEN`, `CRCLENGTH`
- Inline TX setters/getters for packet size, offset, OWN, MAC ID, queue, rate ID, security type, aggregation, RTS/CTS, bandwidth, subcarrier, buffer size, sequence, and DMA addresses.
- Inline RX getters/setters for packet length, CRC/ICV, driver info size, shift, PHY status, SW decrypt, OWN, MAC ID, aggregation, report type, rate, wake-match bits, bandwidth, timestamp, and buffer address.
- Early-mode setters:
  - `set_earlymode_pktnum()`
  - `set_earlymode_len0()` through `set_earlymode_len4()`
- Packed structures:
  - `struct phy_status_rpt`
  - `struct rx_fwinfo_8821ae`
  - `struct tx_desc_8821ae`
  - `struct rx_desc_8821ae`
- Public functions declared for TRX HAL ops.

## Control flow
- The header has no standalone runtime flow, but its inline helpers perform descriptor mutation and extraction using little-endian bit operations.
- `clear_pci_tx_desc_content()` zeroes only up to `TX_DESC_NEXT_DESC_OFFSET` when a larger TX descriptor structure is passed, preserving the hardware-defined next-descriptor area.
- `RTL8821AE_RX_HAL_IS_CCK_RATE()` classifies CCK receive rates for separate PHY status handling.

## Dependencies
- Kernel endian/bit helpers such as `le32p_replace_bits()`, `le32_get_bits()`, `cpu_to_le32()`, and `le32_to_cpu()`.
- mac80211/rtlwifi types including `struct ieee80211_hw`, `struct ieee80211_hdr`, `struct ieee80211_tx_info`, `struct ieee80211_sta`, `struct sk_buff`, `struct rtl_stats`, and `struct rtl_tcb_desc`.
- Rate constants like `DESC_RATE1M` and `DESC_RATEMCS*` from chip/common headers included by users of this header.

## Integration points
- Consumed directly by `rtl8821ae/trx.c`.
- HAL ops in `sw.c` expose the declared functions to common rtlwifi PCI code.
- Descriptor layouts mirror the RTL8821AE hardware contract for PCI DMA rings.

## Risks
- The packed C bitfield structures are documentation-like but may be compiler/layout sensitive; the operational code relies mostly on explicit little-endian helpers.
- Bit masks and dword offsets are hardware-critical. A one-bit error can break ownership, DMA addresses, rate selection, encryption flags, or RX parsing.
- `USB_HWDESC_HEADER_LEN` is used by PCI descriptor code despite its name; changing it affects descriptor offset programming.
- `clear_pci_tx_desc_content()` intentionally limits clearing to 40 bytes for larger structures; callers must understand which bytes must persist.

## Test/build signals
- Successful build confirms all inline helpers compile with current kernel bit APIs.
- Descriptor-size expectations can be validated through TX/RX ring operation and hardware OWN-bit transitions.
- Runtime signs include correct RX length/rate parsing, successful TX completion, and no descriptor-related warnings from `rtl8821ae_set_desc()` or `rtl8821ae_get_desc()`.
