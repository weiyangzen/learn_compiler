# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/util.c

## Purpose
This file provides small skb alignment helpers for MT7601U 802.11 header padding. The device TX path needs 4-byte alignment when the 802.11 header length is not naturally aligned.

## Important APIs/data structures
- `mt76_insert_hdr_pad()` inserts a two-byte pad after pushing room before unaligned 802.11 headers.
- `mt76_remove_hdr_pad()` reverses the two-byte pad when reporting TX status.
- Both helpers operate directly on `struct sk_buff` data and use mac80211 header length helpers.

## Control flow
On transmit, `mt76_insert_hdr_pad()` checks the 802.11 header length. If it is already 4-byte aligned, it returns without changes. Otherwise it ensures two bytes of headroom with `skb_cow()`, pushes two bytes, moves the original header forward, and zeroes the inserted pad. On completion, `mt76_remove_hdr_pad()` moves the header back and pulls the skb by two bytes.

## Dependencies
The file includes `mt7601u.h`, which provides skb/mac80211 declarations through include chains. It is used by `tx.c`.

## Integration points
`mt7601u_tx()` calls insertion before building TXWI and DMA headers. `mt7601u_tx_status()` calls removal after stripping TXWI so mac80211 receives the original frame layout.

## Risks
These helpers assume the caller has checked whether padding is required and removes padding only when it was inserted. Incorrect use can corrupt frame headers. Any change to TX descriptor layout must preserve the order of padding and descriptor removal.

## Test/build signals
Build coverage comes through `tx.c`. Runtime signals include successful transmission of QoS and non-QoS frames with varying header lengths, no malformed headers in TX status callbacks, and no skb headroom allocation failures under normal load.
