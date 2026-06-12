# Research: sources/linux/drivers/md/dm-cache-background-tracker.c

## Purpose
`dm-cache-background-tracker.c` tracks background cache-policy work selected by a cache policy but executed later by the dm-cache target. It queues, issues, deduplicates, counts, and completes promotions, demotions, and writebacks keyed by origin block.

## Important APIs and Data Structures
The exported API includes `btracker_create`, `btracker_destroy`, `btracker_queue`, `btracker_issue`, `btracker_complete`, `btracker_nr_demotions_queued`, and `btracker_promotion_already_present`. `struct background_tracker` owns a maximum work limit, atomic counters per operation type, an `issued` list, a `queued` list, and an rb-tree named `pending`. `struct bt_work` comes from the header and wraps a `struct policy_work` with list and rb-tree nodes. Allocation uses the exported `btracker_work_cache` slab cache pointer.

## Control Flow
Creation initializes counters, lists, and the pending tree. `btracker_queue` allocates a `bt_work` unless the total pending limit is reached, copies the caller's `policy_work`, inserts it into the pending rb-tree by `oblock`, and places it either on `queued` or directly on `issued` when the caller requests the internal work pointer. `btracker_issue` moves the oldest queued item to `issued`. `btracker_complete` converts the `policy_work *` back to `bt_work`, decrements counters, erases it from the rb-tree, removes it from its list, and frees it.

## Dependencies
The implementation depends on `dm-cache-background-tracker.h`, `dm-cache-policy.h` types, kernel lists, rbtrees, atomics, slab allocation, and dm logging helpers. It uses `from_oblock` from `dm-cache-block-types.h` through policy types.

## Integration Points
The SMQ cache policy uses this tracker to hold `POLICY_PROMOTE`, `POLICY_DEMOTE`, and `POLICY_WRITEBACK` operations until the cache target asks for work. The tracker bridges policy decisions with core target migration execution. Callers are expected to provide external locking, normally the policy spinlock, because the tracker intentionally has no internal lock.

## Risks
The pending rb-tree deduplicates only by `oblock`, so mixed operation types for the same origin block are treated as duplicates. `btracker_promotion_already_present` checks for any pending work on the block despite its promotion-oriented name. The header explicitly states no locking is provided; unsynchronized callers can corrupt lists or rbtrees. Destroy requires no issued outstanding work and enforces that with `BUG_ON`.

## Test and Build Signals
Build signals include successful linkage to the slab cache symbol and exported tracker functions. Runtime tests should cover queue limit exhaustion, duplicate oblock rejection, direct-issued work via `pwork`, queued issue order, operation counters, demotion count reporting, completion cleanup, and destruction with queued but unissued work.
