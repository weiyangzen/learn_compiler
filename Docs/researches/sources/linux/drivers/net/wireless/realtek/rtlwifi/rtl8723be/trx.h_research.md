# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/trx.h

## Purpose
This header defines RTL8723BE TX/RX descriptor sizes, inline bitfield accessors, early-mode helpers, PHY/RX status layouts, descriptor bitfield structs, and the public TRX function prototypes.

## Important APIs/Data Structures
- Descriptor constants: `TX_DESC_SIZE`, `RX_DESC_SIZE`, `RX_DRV_INFO_SIZE_UNIT`, `TX_DESC_NEXT_DESC_OFFSET`, `USB_HWDESC_HEADER_LEN`, and `CRCLENGTH`.
- Inline setters/getters use `le32p_replace_bits`, `le32_get_bits`, and little-endian conversion to modify hardware descriptor dwords.
- RX PHY status structures include `phy_rx_agc_info_t`, `phy_status_rpt`, and `rx_fwinfo_8723be`.
- Packed descriptor documentation structs `tx_desc_8723be` and `rx_desc_8723be` mirror hardware layout.
- Prototypes expose TX fill, command descriptor fill, RX query, generic descriptor get/set, TX descriptor closed check, and TX polling.

## Control Flow
Inline helpers are used by `trx.c` while constructing or parsing descriptors. They encode field placement across little-endian dwords, including OWN bits, queue selection, rates, security type, aggregation, bandwidth, sequence, buffer addresses, RX status, wake-match status, and early-mode aggregate lengths.

## Dependencies
- Requires Linux bit macros, endian helpers, `memset`, and mac80211/rtlwifi type declarations from including contexts.
- The packed structs depend on compiler bitfield layout guards for little versus big endian, although runtime code primarily uses accessor helpers.

## Integration Points
- `trx.c` is the primary consumer.
- `sw.c` exposes the TRX functions through `rtl8723be_hal_ops`.
- PCI ring management in rtlwifi core calls generic descriptor get/set operations that are backed by these helpers.

## Risks
- Hardware descriptor layout is unforgiving; wrong bit masks or dword offsets break DMA ownership, buffer addressing, rate control, or RX parsing.
- The `tx_desc_8723be` struct documents more fields than the 40-byte base descriptor size used by some clearing paths, so accessor-based code is safer than direct struct writes.
- Endianness-sensitive bitfields should not replace the existing explicit little-endian helper usage.
- Header constants named for USB descriptor length are reused for PCI descriptors, reflecting inherited Realtek naming.

## Test/Build Signals
- Build signal: inline helpers compile with all kernel endian/bit helpers and prototypes match `trx.c`.
- Runtime signal: TX/RX descriptor ownership toggles correctly, buffer addresses are valid, and no descriptor WARN_ONCE paths trigger.
- Hardware signal: stable TX/RX traffic across data, management, encrypted, AMPDU, and wake-report cases.
