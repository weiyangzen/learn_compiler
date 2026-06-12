# Research: sources/linux/lib/stackdepot.c

## Purpose
`stackdepot.c` stores unique stack traces and returns compact handles for later lookup, printing, and optional refcounted lifetime management. It deduplicates stack traces in a hash table and stores records in page-sized pools to support sanitizers, debugging, and allocation tracking.

## Important APIs/Data Structures
- Public APIs include `stack_depot_request_early_init()`, `stack_depot_early_init()`, `stack_depot_init()`, `stack_depot_save_flags()`, `stack_depot_save()`, `stack_depot_fetch()`, `stack_depot_put()`, `stack_depot_print()`, `stack_depot_snprint()`, `stack_depot_set_extra_bits()`, and `stack_depot_get_extra_bits()`.
- `struct stack_record` is the stored record type from `linux/stackdepot.h`.
- Global state includes `stack_table`, `stack_hash_mask`, `stack_pools`, `new_pool`, `pools_num`, `pool_offset`, and `free_stacks`.
- `pool_lock` protects pool and freelist mutation; hash lookup uses RCU traversal.
- Debugfs stats expose pool count and counters for persistent/refcounted records.

## Control Flow
Initialization either happens early through memblock or later through `kvzalloc`/`kvcalloc`, with hash table sizing based on memory size or a fixed KASAN-friendly order. Saving a stack filters IRQ frames, hashes the entries, searches locklessly, preallocates a pool page if allowed, then locks and searches again before inserting a new record. Refcounted records can be freed with `stack_depot_put()`, which removes them from the hash list under RCU and later reuses them from an LRU-style freelist after an RCU grace period.

## Dependencies
The file depends on debugfs, memblock, page allocation, `jhash2()`, stacktrace helpers, KASAN/KMSAN hooks, RCU list traversal, raw spinlocks, refcounts, printk deferred sections, and boot parameters.

## Integration Points
Sanitizers and debugging subsystems store stack traces here to avoid repeated full-stack allocations. Handles are stable compact values containing pool index, offset, and extra bits. Debugfs creates `stackdepot/stats` at late init when not disabled.

## Risks
This code is used from constrained contexts, including NMI and allocator paths, so allocation and locking rules are strict. Refcounted reuse depends on RCU grace-period cookies; premature reuse would corrupt lockless readers. Pool limits are configurable but bounded, and reaching the limit causes handle allocation failure. This source snapshot includes duplicated assignments/returns in a few places, which should be reviewed as possible merge or generation artifacts even if harmless to semantics.

## Test/Build Signals
Build signals include `CONFIG_STACKDEPOT_ALWAYS_INIT`, KASAN/KMSAN, debugfs, and `CONFIG_STACKDEPOT_MAX_FRAMES`. Runtime validation should cover early and late initialization, duplicate stack deduplication, refcount get/put and reuse, max-pool exhaustion, NMI best-effort locking, and debugfs stats. No dedicated selftest appears in this listed subset.
