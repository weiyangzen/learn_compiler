# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2800usb.h

## Purpose
`rt2800usb.h` defines USB-specific RT2800 firmware and descriptor constants. It documents the USB TXINFO, RXINFO, and trailing RXD hardware formats used by `rt2800usb.c`.

## Important APIs/Data Structures
The header defines `FIRMWARE_RT2870`, USB firmware `FIRMWARE_IMAGE_BASE`, `TXINFO_DESC_SIZE`, `RXINFO_DESC_SIZE`, TXINFO fields for packet length, WIV, QSEL, aggregation flags, and burst flags, RXINFO packet length, and RXD flags for frame type, address match, CRC/cipher errors, AMSDU, HTC, RSSI, L2 padding, AMPDU, decrypt status, cipher algorithm, last AMSDU, and PLCP signal.

## Control Flow
`rt2800usb_write_tx_desc()` writes TXINFO word 0 using these fields before USB bulk transmission. `rt2800usb_fill_rxdone()` reads RXINFO at the beginning of the skb, uses the packet length to locate the trailing RXD, interprets these RXD fields, and then passes RXWI processing to common RT2800 logic.

## Dependencies
The descriptor field macros depend on `FIELD32`. The constants are consumed by the USB driver and implicitly by common queue/skb descriptor code that expects descriptor lengths to be correct.

## Integration Points
Firmware constants integrate with `MODULE_FIRMWARE()` and request-firmware flow. Descriptor sizes contribute to queue initialization and extra TX headroom. RX/TX field definitions integrate USB hardware descriptors with mac80211 RX status and rt2x00 TX descriptor metadata.

## Risks
RX/TX descriptor field mistakes directly affect skb parsing and hardware submission. RXD is placed after the payload in USB RX frames, so packet length interpretation must be exact. Firmware name/base changes would affect all RT2800 USB devices.

## Test/Build Signals
Build signal is successful inclusion by `rt2800usb.c`. Runtime signals include correct TX packet lengths, valid RX packet sizes, accurate CRC/cipher/L2PAD flag propagation, and successful firmware request for `rt2870.bin`.
