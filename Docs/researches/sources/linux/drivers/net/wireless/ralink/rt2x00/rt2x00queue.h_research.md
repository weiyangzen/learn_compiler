# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00queue.h

## Purpose
`rt2x00queue.h` defines the queue model and descriptor summary structures used by all rt2x00 bus and chip drivers. It standardizes queue ids, skb private metadata, RX/TX completion summaries, TX descriptor inputs, queue entries, queue indexes, queue state flags, iteration macros, and descriptor word access helpers.

## Important APIs/Data Structures
- `enum data_queue_qid` names AC queues, management, RX, beacon, ATIM, and other queue ids.
- `struct skb_frame_desc` is stored in mac80211 skb driver data and tracks descriptor pointers, DMA mapping, IV data, rate reporting, and station association.
- `struct rxdone_entry_desc`, `struct txdone_entry_desc`, and `struct txentry_desc` are transport-independent summaries exchanged between chip drivers and rt2x00lib.
- `struct queue_entry` represents one ring/URB slot; `struct data_queue` owns entry arrays, locks, indexes, queue limits, WMM parameters, descriptor sizes, private data size, and USB endpoint metadata.
- Queue macros iterate over all queues, TX queues, or TX-plus-special queues.
- Inline helpers check empty/full/available/threshold state, detect DMA timeout, and read/write little-endian descriptor words.

## Control Flow
This header has mostly declarative control flow through macros and inlines. Queue iteration starts from `rt2x00dev->rx` and relies on the queue array layout created by `rt2x00queue_allocate()`. Descriptor access helpers isolate CPU/endian conversion so chip drivers can write descriptor words consistently.

## Dependencies
It depends on `<linux/prefetch.h>`, sk_buff/mac80211 types visible from include order, DMA address types, rt2x00 rate/cipher enums from `rt2x00reg.h`, and device structures declared elsewhere in the rt2x00 core.

## Integration Points
This is the central contract between `rt2x00mac.c`, `rt2x00queue.c`, `rt2x00mmio.c`, `rt2x00usb.c`, and chip drivers such as RT61 PCI. Bus layers fill per-entry private data; chip drivers consume `txentry_desc` and produce `rxdone_entry_desc`/`txdone_entry_desc`; mac80211-facing code observes queue state through helpers.

## Risks
`struct skb_frame_desc` must fit in `IEEE80211_TX_INFO_DRIVER_DATA_SIZE`; the build-time assertion in `get_skb_frame_desc()` protects this. Queue array iteration assumes contiguous layout and correct `data_queues`/`tx_queues` values. Descriptor helpers do not bounds-check word indexes. Timeout detection assumes `last_action` is updated consistently when ownership changes.

## Test/Build Signals
Build signals include the `BUILD_BUG_ON` size check, successful compilation of queue macros across all bus drivers, and type correctness of descriptor helpers. Runtime signals include correct queue counts, no invalid queue-index errors, accurate queue fullness/threshold behavior, and chip descriptors showing correct little-endian fields.
