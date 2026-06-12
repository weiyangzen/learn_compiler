# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_counter.c

## Purpose
`prestera_counter.c` manages hardware counter allocation and polling for Prestera ACL and other clients. It groups counters into hardware blocks, allocates individual counter IDs, periodically fetches statistics in bulk, and returns deltas to callers.

## Important APIs/Data Structures
The public functions are `prestera_counter_init()`, `prestera_counter_fini()`, `prestera_counter_get()`, `prestera_counter_put()`, and `prestera_counter_stats_get()`. Private structures are `prestera_counter` and `prestera_counter_block`. The file uses IDR per block, a dynamically sized block list, per-block stats arrays, per-counter flags, refcounts, and delayed work.

## Control Flow
Initialization allocates the global counter object, initializes the block list and mutex, stores it on `sw->counter`, and schedules delayed polling. `prestera_counter_get()` finds or creates a non-full block for a client, allocates a counter ID with `idr_alloc_cyclic()`, and marks counters allocated during an update as invalid until the next clean poll. The polling worker triggers hardware collection for one block, reschedules quickly while fetching bulk chunks, updates cached stats, clears invalid counters, advances to the next block, and reschedules at the normal poll interval. `prestera_counter_stats_get()` returns cached packets/bytes and clears the slot.

## Dependencies
The file depends on Prestera hardware counter APIs, delayed work, mutexes, IDR, refcounting, and ACL clients that allocate counters for count actions.

## Integration Points
`prestera_acl.c` allocates counters during count action construction, releases them during rule-entry destruction, and fetches rule stats through `prestera_counter_stats_get()`. Hardware access is performed through `prestera_hw_counter_block_get/release`, `prestera_hw_counter_trigger`, `prestera_hw_counters_get`, `prestera_hw_counter_abort`, and `prestera_hw_counter_clear`.

## Risks
The delayed worker and allocation/free paths run without RTNL assumptions, so block and counter locking must be correct. Counters allocated while a block is updating are marked invalid to avoid stale stats; missing that state would report old traffic. Block refcounts must prevent freeing while polling. Error paths around hardware abort and block release must leave polling able to continue.

## Test/Build Signals
Build signals include hardware counter APIs and delayed work infrastructure resolving. Runtime signals include successful counter allocation under ACL count actions, periodic stats updates, zeroed stats on freshly allocated counters, correct counter release and hardware clear, no WARNs on fini, and stable behavior with multiple clients/blocks.
