# Research: sources/linux/drivers/net/wireless/realtek/rtw88/tx.h

## Purpose
This header defines the rtw88 TX descriptor hardware layout, queue-select values, descriptor bit masks, exported TX helper prototypes, queue mapping APIs, and checksum helpers shared by all HCI transports.

## Important APIs/Data Structures
- `struct rtw_tx_desc` is the packed 10-word TX descriptor.
- `RTW_TX_DESC_W*` masks encode packet size, offset, BMC, queue select, MAC ID, rate ID, security type, aggregation, RTS, data rate, bandwidth, LDPC/STBC, software sequence, checksum, DMA aggregation count, hardware sequence, and TIM offset.
- `enum rtw_tx_desc_queue_select` enumerates TID, beacon, high, management, and H2C queue-select values.
- Prototypes cover TX submission, TXQ lifecycle/work, descriptor filling, TX report handling, reserved-page/H2C SKB builders, and queue mapping.
- `fill_txdesc_checksum_common()` computes the common XOR checksum over descriptor words.

## Control Flow
The inline checksum helper clears the checksum field, XORs 16-bit words over the descriptor, and writes the result back into word 7. `rtw_tx_fill_txdesc_checksum()` dispatches to the chip-specific checksum op.

## Dependencies
The header relies on Linux endian/bitfield helpers, mac80211 SKB/TX types, rtw88 queue enums, `struct rtw_dev`, `struct rtw_tx_pkt_info`, and chip ops.

## Integration Points
All transports include this header to prepare descriptors before writing SKBs to USB, SDIO, or PCI. Firmware reserved-page code and H2C command paths use the declared builders.

## Risks
Descriptor mask drift breaks hardware TX. The checksum helper assumes the caller supplies the correct descriptor word count for the chip. `struct rtw_usb_tx_data` and `struct rtw_sdio_tx_data` store sequence numbers in mac80211 driver data, so size assumptions must hold.

## Test/Build Signals
Signals include successful TX descriptor checksum verification in live traffic, no compile-time mask/type errors, and correct queue selection/status behavior across data, management, beacon, high, and H2C packets.
