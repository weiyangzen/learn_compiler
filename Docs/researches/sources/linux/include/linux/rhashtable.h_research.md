# Research: sources/linux/include/linux/rhashtable.h

## Purpose
This header provides the inline-heavy implementation and public operations for Linux resizable, scalable, concurrent hash tables. It supports RCU lookups, per-bucket bit locks, automatic grow/shrink, nulls-list validation during rehash, object replacement, duplicate-key lists through `rhltable`, and table walking.

## Important APIs/data structures
The central implementation structure is `struct bucket_table`, which stores table size, nesting, hash seed, walkers, RCU freeing state, optional future table during rehash, lockdep metadata, and bucket pointers. Key helpers include hash computation, bucket selection, growth/shrink predicates, lock/unlock helpers, RCU dereference helpers, nulls markers, and iteration macros. Public operations include lookup variants, insert variants, lookup-and-insert variants, remove, replace, walk enter/start/next/stop/exit, free/destroy, and `rhltable` wrappers.

## Control flow
Lookup computes the bucket using the current table seed, walks the RCU chain, checks nulls markers, and restarts on a future table during resize. Insert takes the target bucket lock, checks for rehash in progress, detects duplicates unless in list mode, enforces elasticity/max-size limits, inserts at the head, increments element count, and queues resize work when the load is high. Remove and replace lock the bucket in the current and possible future tables until the object is found or absent.

## Dependencies
The header depends on error handling, IRQ work, jhash, nulls lists, workqueues, RCU lists, bit spinlocks, lockdep, RCU primitives, atomic counters, and `rhashtable-types.h`.

## Integration points
It integrates with kernel subsystems needing concurrent hash maps, including networking tables and caches. Workqueue/IRQ-work integration handles deferred resize. RCU integration allows lockless readers under the required read-side critical section.

## Risks
The API has strict concurrency contracts: normal lookup requires RCU read lock; fast lookup briefly takes it internally but only protects returned objects if another lifetime mechanism exists. Hash/compare parameters must match table initialization. Elasticity and max-size errors (`-E2BIG`, `-EEXIST`, `-ENOENT`, `-EINVAL`) must be handled. Objects must not be freed before RCU readers are safe.

## Test/build signals
Build signals include broad subsystem compilation against inline macros. Runtime signals include hash table selftests, successful concurrent lookup/insert/remove, resize under load, shrink when enabled, duplicate-key behavior for `rhltable`, walker behavior across resize, and lockdep/RCU validation.
