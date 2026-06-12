# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76_connac2_mac.h

## Purpose
`mt76_connac2_mac.h` defines Connac2-era MAC descriptor, TX status, RX descriptor, RX vector, and command TX metadata bitfields. Although it is shared across drivers, MT7615/MT7663 code uses several constants from this header for TXD size, CT parse length, firmware TXP metadata, RX/TX status interpretation, and fixed-rate encoding.

## Important APIs/Data Structures
- Enums define TX header format, TX packet type, LMAC queue ids, TX status format, MCU port queue ids, TX port ids, and fragment state.
- TXD bitfields `MT_TXD0_*` through `MT_TXD8_*` describe queue id, packet format, WLAN index, header format, TID, frame type/subtype, fixed rate, PN, TX status pid, antenna/rate, A-MSDU, and checksum fields.
- TX status fields `MT_TXS*` describe ACK errors, TX rate, WCID, PID, byte/count statistics, retries, and PPDU/MPDU formats.
- RXD fields describe RX packet length/type, WLAN index, security status, BSSID, header translation, TID, frame flags, checksum status, payload format, and group 4 header data.
- PRXV/CRXV fields describe PHY RX vector rate, NSS, TX mode, GI, STBC, HE RU allocation, HE spatial reuse, BSS color, TXOP, SNR, and frequency offset.
- `MT_CT_PARSE_LEN`, `MT_CT_DMA_BUF_NUM`, and `MT_CT_INFO_*` define firmware command/CT metadata used in MT7615 firmware TXP.

## Control Flow
The header has no executable logic. Runtime code uses these masks with `FIELD_PREP`, `FIELD_GET`, and endian helpers while writing TX descriptors, parsing TX status, reconstructing RX metadata, and decoding HE radiotap information.

## Dependencies
- Depends on Linux bitfield macros and shared mt76/mac80211 PHY type constants.
- Used by `mt76_connac_mac.c` and by MT7615 PCI TX code for CT metadata.

## Integration Points
- `pci_mac.c` uses `MT_CT_PARSE_LEN`, `MT_CT_DMA_BUF_NUM`, and `MT_CT_INFO_*` in firmware TXP construction.
- `mt76_connac_mac.c` uses almost all TXD/TXS/RXD/RXV fields for TXWI writing, TX status accounting, RX rate fill, HE radiotap decode, and reverse header translation.
- MT7615 MAC TXWI writer declared in `mt7615.h` is expected to produce descriptors compatible with these layouts for shared helpers.

## Risks
- Descriptor bit positions are hardware ABI; changes can corrupt TX descriptors or misinterpret RX/TX status.
- Some fields overlap by descriptor format or bus type; callers must use the right format for MMIO versus USB/SDIO.
- `MT_PRXV_NUM_RX` appears to use `BIT(20, 18)`, which is suspicious because multi-bit fields normally use `GENMASK`; code should be checked before relying on it.
- Connac generation drift can make these constants wrong for newer chips; Connac3 has a separate header for that reason.

## Test/Build Signals
- Build signals are mostly indirect through users of masks.
- Runtime validation includes successful TX, accurate TX status rates, correct RX rate/bandwidth/radiotap metadata, and no descriptor-related firmware errors.
- Packet capture radiotap output is a useful regression signal for RXV field definitions.
