# Research: sources/linux/drivers/md/dm-cache-policy-smq.c

## Purpose
`dm-cache-policy-smq.c` implements the stochastic multiqueue cache policy for dm-cache and registers the `smq`, `mq`, `cleaner`, and `default` policy types. It decides when origin blocks should be promoted into cache, which cached blocks should be demoted, and which dirty blocks should be written back.

## Important APIs and Data Structures
The policy exposes a `struct dm_cache_policy` vtable with lookup, lookup-with-work, background-work retrieval/completion, dirty updates, mapping load/invalidate, hint retrieval, residency, tick, migration gating, and legacy `mq` config hooks. `struct smq_policy` holds the vtable, lock, cache sizing, hotspot sizing, entry allocators, hit bitsets, hotspot/clean/dirty queues, stats, hash tables, sentinel periods, promotion thresholds, background tracker, and cleaner/migration flags.

The policy uses compact indexed `struct entry` objects rather than pointers in queues. `struct queue` is a multi-level queue made from intrusive indexed lists; `struct smq_hash_table` maps origin blocks to entries; `struct entry_alloc` manages fixed index ranges for sentinels, hotspot entries, and cache entries. Sentinels mark writeback and demotion boundaries in the queues.

## Control Flow
Creation calculates hotspot geometry, allocates a shared entry space, initializes sentinel/cache/hotspot allocators, allocates hit bitsets and hash tables, initializes three queues, inserts sentinels, creates a background tracker, and returns the policy vtable. Lookup first checks the cache hash. Hits update cache stats and requeue the entry by level. Misses update the hotspot queue and stats, then `should_promote` compares the hotspot level against read/write promotion thresholds or uses fast-copy write promotion.

Promotion reserves a free cache entry and queues `POLICY_PROMOTE` through the background tracker. If no free entry is available, the policy queues demotion or writeback work. Background work retrieval first issues already queued tracker work, then opportunistically queues writeback if the clean target is not met. Completion updates queues and hash tables: successful promotions insert the new mapping, successful demotions remove and free entries, and writebacks clear pending state and requeue.

## Dependencies
The file depends on `dm-cache-background-tracker.h`, `dm-cache-policy-internal.h`, `dm-cache-policy.h`, and local `dm.h`. Kernel dependencies include hashing, jiffies, modules, spinlocks, vmalloc, and 64-bit division helpers.

## Integration Points
The policy registry in `dm-cache-policy.c` discovers these policy types through `dm_cache_policy_register`. The dm-cache target calls the policy vtable on I/O lookup, metadata load, dirty state changes, background migration scheduling, and periodic ticks. The background tracker serializes pending work objects that the target later executes. Metadata uses the policy name/version/hint-size and `smq_get_hint` to persist queue levels.

## Risks
Pending work temporarily removes entries from queues, so completion and dirty-state changes must preserve `pending_work` invariants. `smq_invalidate_mapping` contains a FIXME about invalidating a block with pending background work. Hash tables use indexed singly linked lists, so removal depends on correct oblock state. Promotion thresholds are adaptive and depend on periodic ticks; missing ticks can distort behavior. The background tracker limit is hard-coded to 4096. Cleaner mode disables migrations but still uses the same structures for cleaning.

## Test and Build Signals
Build signals include registration of all four policy aliases, module aliases for default/mq/cleaner, and compatibility with the policy vtable. Runtime tests should cover cache hit/miss lookup, hotspot promotion thresholds, fast-copy write promotion, no-free-cache demotion path, dirty writeback scheduling, background completion success/failure for each operation, metadata load with and without hints, invalidation, tick-driven sentinel and threshold updates, cleaner behavior, and legacy mq config acceptance.
