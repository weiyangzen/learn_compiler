# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/trx.h

## Purpose

`trx.h` defines RTL8188EE descriptor sizes, endian-safe descriptor accessors, PHY-status structures, TX/RX descriptor layouts, early-mode helpers, CCK-rate classification, and public TRX function prototypes.

## Important APIs/Data Structures

Important constants include `TX_DESC_SIZE`, `RX_DESC_SIZE`, `RX_DRV_INFO_SIZE_UNIT`, `USB_HWDESC_HEADER_LEN`, and `CRCLENGTH`. Inline helpers set or get individual fields in little-endian TX/RX descriptors with `le32p_replace_bits()` and `le32_get_bits()`. Structures include `phy_status_rpt`, `rx_fwinfo_88e`, `tx_desc_88e`, and `rx_desc_88e`. Public prototypes match the implementations in `trx.c`.

## Control Flow

Most "control flow" is compile-time in inline field accessors. Callers invoke setters/getters in a specific descriptor-fill or descriptor-read sequence. `clear_pci_tx_desc_content()` conditionally clears only the portion before the next-descriptor pointer when the requested size is larger than `TX_DESC_NEXT_DESC_OFFSET`.

## Dependencies

The header depends on kernel endian types, bitfield helpers, `memset`, mac80211 types referenced in prototypes, and rtlwifi descriptor enum values supplied by includers. `trx.c` is the main consumer.

## Integration Points

TX and RX paths use these helpers to keep descriptor programming independent of C bitfield packing. Generic rtlwifi PCI code calls the public functions declared here through HAL ops installed in `sw.c`. The PHY status structs are interpreted by RX signal-processing code in `trx.c`.

## Risks

The packed C bitfield structs document layout but are not the primary safe access mechanism; direct use would be endian and compiler-layout sensitive. Inline bit ranges must match RTL8188EE hardware exactly. Descriptor buffer address setters accept `u32`, which assumes the relevant DMA address fits the programmed low word or that higher-word handling is not needed in this path.

## Test/Build Signals

Compile coverage catches prototype and helper syntax errors. Runtime validation includes RX descriptor parsing, TX descriptor ownership transitions, correct DMA addresses, successful encrypted/QoS/AMPDU traffic, and no WARN_ONCE messages from unsupported descriptor names.
