# Research: sources/linux/drivers/net/wireless/broadcom/b43/xmit.h

## Purpose
`xmit.h` defines b43 firmware-facing TX and RX wire formats, PLCP wrapper structs, TX/RX status bit masks, transmit-status representation, key-index conversion helpers, and the exported TX/RX function prototypes used by b43 DMA/PIO and core code.

## Important APIs and Data Structures
- `struct b43_plcp_hdr4` and `struct b43_plcp_hdr6` store PLCP bytes through a packed union of little-endian data and raw bytes.
- `struct b43_txhdr` is the v4 firmware TX header with common fields plus format-specific sub-layouts for firmware header variants 598, 410, and 351.
- `struct b43_txstatus` stores firmware TX completion fields such as cookie, sequence, frame/RTS counts, suppression reason, and ACK flags.
- `struct b43_rxhdr_fw4` describes firmware RX metadata with variant unions and PHY-specific RSSI/power fields.
- Constants define `B43_TXH_MAC_*`, `B43_TXH_EFT_*`, `B43_TXH_PHY_*`, `B43_RX_PHYST*`, `B43_RX_MAC_*`, and `B43_RX_CHAN_*` masks.
- Inline helpers include `b43_txhdr_size()`, `b43_kidx_to_fw()`, `b43_kidx_to_raw()`, and `b43_get_priv_tx_info()`.

## Control Flow
The header itself has no active control flow beyond inline helpers. `b43_txhdr_size()` branches on firmware header format to report the descriptor size expected by TX backends. Key-index helpers branch on firmware revision to translate between raw driver key slots and firmware key numbering. `b43_get_priv_tx_info()` overlays private b43 data onto mac80211 `rate_driver_data` after a build-time size check.

## Dependencies
The header includes `main.h` for core b43 types and firmware constants, and `<net/mac80211.h>` for `struct ieee80211_tx_info` and related mac80211 types. It requires `PAD_BYTES`, `FCS_LEN`, `B43_FW_HDR_*`, and `struct b43_wldev` definitions from the wider b43 driver.

## Integration Points
DMA and PIO code use `b43_txhdr_size()`, `struct b43_txhdr`, and `struct b43_private_tx_info` while mapping descriptors. `xmit.c` implements all declared PLCP, TX header, RX, TX status, suspend, and resume functions. Security setup and RX/TX paths use the key-index conversion helpers to bridge hardware/firmware key slots.

## Risks
Packed firmware structs are ABI-sensitive; field movement, padding changes, or endian mistakes would break device communication. The firmware key-index API threshold is marked uncertain, so older firmware behavior may be fragile. Several masks are hardware contracts and need exact values. `b43_txhdr_size()` must remain synchronized with `struct b43_txhdr` format unions and backend descriptor allocation.

## Test/Build Signals
Strong build signals include successful compilation with `BUILD_BUG_ON` in `b43_get_priv_tx_info()` and no packed-struct layout warnings. Runtime validation comes from successful TX on all supported firmware header formats, correct encryption key use across firmware revisions, and RX status fields matching observed channel/rate data.
