# Research: sources/linux/lib/rhashtable.c

## Purpose
This file implements Linux's resizable, scalable, concurrent hash table and hash-list table core. It supports RCU lookups, per-bucket locking for updates, asynchronous growth/shrink rehashing, nested bucket allocation for atomic contexts, and iterator support across resizes.

## Important APIs/Data Structures
Key structures include `struct rhashtable`, `struct rhltable`, `struct bucket_table`, `struct rhash_head`, `struct rhlist_head`, `struct rhashtable_iter`, and nested bucket `union nested_table`. Exported APIs include lockdep helpers, `rhashtable_insert_slow()`, walk functions, `rhashtable_init_noprof()`, `rhltable_init_noprof()`, `rhashtable_free_and_destroy()`, `rhashtable_destroy()`, and nested bucket helpers.

## Control Flow
Initialization validates key/hash parameters, chooses an initial power-of-two size, sets default jhash functions when needed, allocates a bucket table, and initializes resize work. Insert slow path runs under RCU, hashes the object, locks a bucket, checks for duplicates or rhlist chaining, inserts, increments element count, and queues resize work when thresholds are crossed. Rehashing attaches a future table, migrates old bucket chains one entry at a time, publishes the new table, updates walkers, and frees the old table after RCU. Walkers register with a table, start under RCU, tolerate resize by returning `-EAGAIN`, and must be stopped/exited by the caller. Destruction drains irq/work resize paths, optionally frees each object, and releases all current/future tables.

## Dependencies
The file depends on atomics, RCU list primitives, bit spinlocks through rhashtable helpers, workqueues, irq_work, random hash seeds, jhash, kvmalloc/vmalloc fallback allocation, lockdep, and scheduler rescheduling points.

## Integration Points
Many kernel subsystems configure `struct rhashtable_params` with object offsets, key offsets/lengths, hash functions, and compare functions. `rhltable_init_noprof()` enables duplicate-key lists by setting `ht.rhlist`. Async resize integrates with process-context work and irq_work to avoid lock-order problems on insertion paths.

## Risks
Caller synchronization contracts are strict: destruction requires no concurrent writes, walkers require balanced enter/start/stop/exit, and lookups must obey RCU rules. Resizing uses future tables, so insert/delete/lookup code must handle old and new tables until migration completes. Nested tables are used when atomic allocation cannot allocate a flat bucket array, adding complexity and partial-allocation failure modes. Elasticity checks can reject insertion under long chains unless `insecure_elasticity` is set.

## Test/Build Signals
No local test file is listed for rhashtable in this work item. Build coverage comes from exported users. Runtime signals include lockdep checks under `CONFIG_PROVE_LOCKING`, resize worker behavior, and caller-visible errors such as `-EEXIST`, `-E2BIG`, `-ENOMEM`, or walker `-EAGAIN`.

