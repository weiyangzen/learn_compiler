# Research: sources/linux/drivers/md/dm-vdo/funnel-queue.c

## Purpose
`funnel-queue.c` implements the non-inline consumer side and lifecycle of a multi-producer, single-consumer queue. It is used as a low-overhead handoff primitive for work completions and indexer requests.

## Important APIs/Data Structures
- `vdo_make_funnel_queue()` allocates and initializes the queue with a permanent stub entry.
- `vdo_free_funnel_queue()` frees the queue object.
- `vdo_funnel_queue_poll()` removes the oldest non-stub entry for the single consumer.
- `vdo_is_funnel_queue_empty()` reports retrievable emptiness.
- `vdo_is_funnel_queue_idle()` reports whether there are no retrievable or in-progress producer entries.
- Private `get_oldest()` handles stub removal, producer transition races, and stub reinsertion.

## Control Flow
Creation initializes `newest` and `oldest` to the stub. Producers use the inline `vdo_funnel_queue_put()` from the header. The consumer calls `get_oldest()`, which skips the stub, distinguishes empty state from producer-preemption windows, reinserts the stub when the consumer reaches the apparent tail, and returns an entry only when it is safe to dequeue. `vdo_funnel_queue_poll()` then advances `oldest`, applies a read barrier, prefetches the next entry, clears the returned link, and hands ownership back to the caller.

## Dependencies
The implementation depends on local CPU prefetch helpers, memory allocation, assertions/status values, and Linux atomic/read-write-once/barrier semantics via the header.

## Integration Points
`funnel-workqueue.c` uses it per priority list for VDO completions. `indexer/funnel-requestqueue.c` uses two queues for main and retry request streams. The queue itself does not own entries; callers embed `struct funnel_queue_entry` and derive containing structures after polling.

## Risks
- Only one consumer may poll; multiple consumers have undefined behavior.
- A preempted producer between `xchg()` and `previous->next` can temporarily hide later entries, so consumers must tolerate null polls during transition.
- `empty` and `idle` are different; using the wrong predicate can cause missed dormancy or spin behavior.
- Entry lifetime is caller-owned and requires callers not to free an entry until after it is returned by the consumer.

## Test/Build Signals
Concurrency tests should stress multiple producers with one consumer, producer preemption windows, stub reinsertion, idle-vs-empty behavior, and immediate reuse/freeing of returned entries. Build signals include successful inlining of producer enqueue from `funnel-queue.h`.
