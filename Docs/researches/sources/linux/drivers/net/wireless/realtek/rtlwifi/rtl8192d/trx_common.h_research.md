# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/trx_common.h

## Purpose
This header defines RTL8192D TX/RX descriptor bitfield accessors, early-mode descriptor helpers, RX firmware-info layout, and TRX common function prototypes.

## Important APIs/Data Structures
It defines `RX_DRV_INFO_SIZE_UNIT`, `enum rtl92d_rx_desc_enc`, many inline setters/getters for TX and RX descriptor dwords, early-mode packet length helpers, and packed `struct rx_fwinfo_92d`. Function prototypes expose RX query and descriptor get/set routines.

## Control Flow
Inline functions perform direct little-endian bitfield reads and writes using `le32_get_bits` and `le32p_replace_bits`. There is no broader control flow in the header.

## Dependencies
The header depends on Linux endian and bitfield helpers, `__le32`, kernel integer types, SKB/mac80211 types through included users, and RTL descriptor layout assumptions.

## Integration Points
`trx_common.c` uses the accessors to decode RX status and hand descriptor ownership to hardware. PCI-specific TX code in the same driver family uses TX descriptor setters when filling DMA descriptors.

## Risks
Descriptor bit definitions are hardware ABI. Any wrong bit range, endian conversion, or dword index can break DMA, encryption status, rates, timestamps, or ownership. Packed firmware-info bitfields depend on endian configuration.

## Test/Build Signals
Compilation validates inline accessors. Runtime validation includes DMA ring operation, correct RX status flags, correct TX buffer addresses, and no descriptor ownership races.
