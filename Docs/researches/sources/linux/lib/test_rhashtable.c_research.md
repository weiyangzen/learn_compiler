# Research: sources/linux/lib/test_rhashtable.c

## Purpose

`test_rhashtable.c` validates and benchmarks the resizable hash table and rhlist table APIs. It covers insertion, lookup, deletion, table walking, maximum-size enforcement, duplicate-key rhlist insertion, concurrent access from kthreads, and rhltable add/remove patterns.

## Important APIs and Data Structures

- Module parameters include `parm_entries`, `runs`, `max_size`, `shrinking`, `size`, `tcount`, and `enomem_retry`.
- `struct test_obj` stores a key value and `struct rhash_head` for normal rhashtable tests.
- `struct test_obj_rhl` stores a key value and `struct rhlist_head` for duplicate/rhlist tests.
- `struct thread_data` owns per-thread objects for concurrent insertion/lookup/removal.
- `test_rht_params` and `test_rht_params_dup` define hash-table offsets, key lengths, hash functions, comparison functions, sizing hints, and shrinking behavior.

## Control Flow

`test_rht_init()` clamps entry count, configures rhashtable params, allocates objects, and runs the basic insert/lookup/delete benchmark `runs` times. `test_rhashtable()` inserts even-numbered keys, walks bucket stats, verifies lookups under RCU, removes all entries, and reports duration. The init path then checks maximum-size enforcement, runs duplicate insertion tests through fast and slow rhlist paths, and optionally starts `tcount` kthreads for concurrent insertion, lookup, stepwise removal, and repeated lookup validation. Finally it runs `test_rhltable()` on a smaller entry count because removal is expensive.

## Dependencies

The module depends on jhash, kthreads, RCU, rhashtable/rhltable internals, random numbers, vmalloc, wait queues, and slab allocation.

## Integration Points

The file directly uses `rhashtable_init()`, `rhashtable_insert_fast()`, `rhashtable_lookup_fast()`, `rhashtable_remove_fast()`, `rhashtable_walk_*()`, `rhashtable_destroy()`, `rhashtable_insert_slow()`, `rhltable_init()`, `rhltable_insert()`, `rhltable_lookup()`, `rhltable_remove()`, and `rhltable_destroy()`. It also tests RCU-protected iteration through `rhl_for_each_entry_rcu()`.

## Risks

Some failures are warnings rather than hard return failures, especially in bucket-stat and duplicate tests. `enomem_retry` can mask transient `-ENOMEM` by retrying insertions. Large entry/thread counts can consume significant memory and runtime. The concurrent test relies on wait-queue coordination to release all threads together; interrupted waits are logged.

## Test and Build Signals

The module logs per-run duration, average time, max-size enforcement result, duplicate-insertion diagnostics, concurrent thread failures, and rhltable return code. Serious basic-test failures return `-EINVAL` or allocation errors, but several subtests report anomalies through `WARN()`/`pr_warn()` and still allow init to return `0`.
