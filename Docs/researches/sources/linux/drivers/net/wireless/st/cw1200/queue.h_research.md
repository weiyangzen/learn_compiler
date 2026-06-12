# Research: sources/linux/drivers/net/wireless/st/cw1200/queue.h

## Purpose
This header defines CW1200 TX queue data structures and public queue-management APIs.

## Important APIs/data structures
`struct cw1200_queue` contains queue capacity, queued/pending/sent counters, a fixed item pool, queued/free/pending lists, link-map cache, overfull state, spinlock, queue ID, generation, GC timer, and TTL. `struct cw1200_queue_stats` aggregates per-link queued counts across queues and stores the SKB destructor. `struct cw1200_txpriv` carries link ID, raw link ID, TID, rate ID, and frame offset. Packet ID helper inlines extract queue ID and generation.

## Control flow
The header's APIs support lifecycle, enqueue, dequeue for transmit, requeue, remove on confirmation, lookup, lock/unlock, timestamp lookup, and aggregate emptiness checks. The implementation coordinates mac80211 backpressure and firmware confirmations.

## Dependencies
It forward-declares SKB, WSM TX, mac80211 TX info, CW1200 common state, and TX private data. It relies on Linux list/timer/spinlock definitions through including contexts.

## Integration points
`cw1200_common` embeds four `cw1200_queue` instances plus shared stats. TX construction and BH transmission use the packet IDs and TX private metadata. STA flush and AP power-save paths depend on queue emptiness/link accounting.

## Risks
The queue contract depends on packet IDs being treated as opaque outside queue helpers except for documented queue ID/generation extraction. The destructor callback owns final SKB cleanup and must handle all clear/remove/TTL paths.

## Test/build signals
Compilation validates prototypes across TX/RX, main, BH, STA, and debug code. Runtime signals are stable queue lengths in debugfs, successful flush waits, and no leaked or double-freed SKBs.
