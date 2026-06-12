# Research: sources/linux/drivers/net/wireless/st/cw1200/queue.c

## Purpose
This file implements CW1200's O(1)-style TX queue allocator, pending list, per-link accounting, queue backpressure, stale packet detection, and TTL garbage collection.

## Important APIs/data structures
Public functions initialize/deinitialize queue stats and queues, put/get/requeue/remove frames, clear queues, lock/unlock mac80211 queues, fetch SKBs by packet ID, query transmit timestamps, and test stats emptiness. Private `struct cw1200_queue_item` stores list node, SKB, packet ID, timestamps, TX private metadata, and generation. Packet IDs encode queue generation, queue ID, item generation, and item ID.

## Control flow
`cw1200_queue_put` moves an item from free pool to queued list, assigns a packet ID, updates link maps, and stops the mac80211 queue when near capacity. `cw1200_queue_get` selects an eligible link, stamps the WSM packet ID, moves the item to pending, and decrements queued stats. Confirmations call `cw1200_queue_remove`; failed transmissions call `cw1200_queue_requeue`. TTL GC drops expired queued frames and invokes the SKB destructor after releasing locks.

## Dependencies
It depends on mac80211 queue control, SKB ownership, jiffies/timers, `cw1200_common`, debug counters, and PM stay-awake support.

## Integration points
TX/RX and BH code use queue get/remove/requeue paths for firmware TX confirmations. `main.c` initializes four queues and shared stats. `sta.c` uses flush/clear behavior through the queue APIs.

## Risks
Packet ID parsing must validate generation and capacity before accessing pool items; the code takes `item = &queue->pool[item_id]` before the capacity check, which is a sensitive assumption on packet IDs from firmware/local state. Counter updates span per-queue and global locks. Destructor calls are deferred to avoid lock-side effects.

## Test/build signals
Runtime signals are correct mac80211 queue stop/wake, no stale confirmation mishandling, waitqueue wakeups when links empty, TTL drop accounting, and no queue counter underflow during flush/requeue/remove.
