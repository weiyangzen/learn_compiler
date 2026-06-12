# Research: sources/linux/drivers/md/bcache/util.h

## Purpose
`util.h` is bcache's shared utility header. It provides debugging assertions, heap and FIFO macros, a fixed array allocator, safe numeric parsing declarations/macros, sysfs time-stat helpers, rate-limit declarations, red-black-tree helper macros, CRC64 helper, a small exponential approximation, and bio utility declarations.

## Important APIs/data structures
Major macro APIs include `DECLARE_HEAP`, `init_heap`, `heap_add`, `heap_pop`, `DECLARE_FIFO`, `init_fifo`, `fifo_push`, `fifo_pop`, `DECLARE_ARRAY_ALLOCATOR`, `array_alloc`, `array_free`, `strtoi_h`, `strtoul_safe`, `strtoul_safe_clamp`, `sysfs_print_time_stats`, `sysfs_time_stats_attribute`, `ewma_add`, `RB_INSERT`, `RB_SEARCH`, `RB_GREATER`, `RB_FIRST`, `RB_LAST`, `RB_NEXT`, `RB_PREV`, `bch_crc64()`, and `fract_exp_two()`.

Important structs are `struct time_stats` and `struct bch_ratelimit`. Extern functions implemented in `util.c` include human-number parsers, `bch_hprint()`, `bch_is_zero()`, `bch_parse_uuid()`, `bch_time_stats_update()`, `bch_next_delay()`, `bch_bio_map()`, and `bch_bio_alloc_pages()`.

## Control flow
Most behavior is macro-expanded at call sites. Heap macros maintain a binary heap in caller-owned storage. FIFO macros maintain a circular buffer using a power-of-two allocation mask. The array allocator stores a free list inside the fixed array elements. RB-tree macros perform typed search/insert operations using caller-provided comparison functions. Time-stat macros format `struct time_stats` fields through sysfs printing helpers. `bch_next_delay()` is declared for ratelimit scheduling, while `bch_ratelimit_reset()` initializes the next timestamp to `local_clock()`.

## Dependencies
The header depends on kernel block, closure, errno, kernel, local clock, llist, ratelimit, vmalloc, workqueue, and crc64 APIs. It assumes some users include `sysfs.h` before using time-stat printing macros because they call `sysfs_print()`. It also uses red-black tree APIs indirectly through macros, and type-generic GNU C extensions such as `typeof` and `__builtin_types_compatible_p`.

## Integration points
The heap and FIFO helpers are used by bcache allocation and cache management code, including `super.c` allocation setup. The parsing and formatting helpers support bcache sysfs code. The rate limiter is used by `writeback.c` for dirty-data writeback pacing. RB-tree helpers support local typed tree operations in bcache subsystems. CRC64 is used for metadata checksums such as priority sets.

## Risks
Macro-heavy utility code has implicit evaluation and type assumptions; callers must provide correct comparator semantics, initialized storage, and enough capacity. FIFO and heap helpers are not internally locked. The array allocator requires elements large enough to store a pointer. `strtoul_safe_clamp()` clamps after parsing into `unsigned long`, so callers must choose variable types and min/max bounds carefully. Time-stat macros require matching sysfs attribute names and units.

## Test/build signals
Compile-time users provide the strongest signal because incorrect macro use usually produces build failures. Runtime signals include stable allocator behavior, no FIFO overrun/underrun in bcache reserve queues, correct writeback pacing from `bch_ratelimit`, and valid sysfs time-stat formatting. Debug builds with `CONFIG_BCACHE_DEBUG` make `EBUG_ON()` and atomic count checks stricter.
