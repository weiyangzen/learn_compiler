# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/dma.h

## Purpose
This header defines MT7601U USB DMA descriptor layout constants, TX/RX info fields, port/type enums, and inline helpers for wrapping SKBs with transmit DMA headers.

## Important APIs/Data Structures
Important definitions include `MT_DMA_HDR_LEN`, `MT_RX_INFO_LEN`, `MT_FCE_INFO_LEN`, `MT_TXD_INFO_*`, `MT_TXD_PKT_INFO_*`, `MT_RXD_INFO_*`, `enum mt76_msg_port`, `enum mt76_info_type`, `enum mt76_qsel`, and `enum mt76_evt_type`. Inline functions `mt7601u_dma_skb_wrap` and `mt7601u_dma_skb_wrap_pkt` prepend TXINFO and pad transfers.

## Control Flow
The inline TX wrapper computes a TXINFO word from rounded SKB length, destination port, descriptor type, and flags; pushes it onto the SKB; and pads the buffer to a 4-byte boundary plus a trailing zero word.

## Dependencies
Dependencies include SKB manipulation, unaligned little-endian helpers, and Linux bitfield macros.

## Integration Points
`dma.c` uses these helpers before submitting packet TX URBs. MCU command paths can use the common descriptor definitions for command/event transfer formats.

## Risks
DMA header length and padding must match hardware expectations. Incorrect qsel, port, or WIV flags can route packets to the wrong hardware queue or break encryption handling.

## Test/Build Signals
Runtime validation comes from successful TX packet transmission and MCU command/event parsing without DMA length errors.
