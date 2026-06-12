# Research: sources/linux/fs/btrfs/misc.h

## Purpose
This header collects small Btrfs utility macros and inline helpers for cleanup attributes, enum bit definitions, bio iteration, conditional waitqueue wakeups, percentage math, power-of-two checks, simple bytenr-indexed rbtree operations, and bitmap range predicates.

## Important APIs/Data Structures
- `AUTO_KFREE` and `AUTO_KVFREE` define cleanup-managed pointer variables initialized to `NULL`.
- `ENUM_BIT(name)` creates an enum bit value from an auto-incremented ordinal.
- Bio helpers include `bio_iter_phys`, `btrfs_bio_for_each_block`, `bio_get_size`, `init_bvec_iter_for_bio`, and `btrfs_bio_for_each_block_all`.
- Wait helpers are `cond_wake_up` and `cond_wake_up_nomb`.
- Math helpers are `mult_perc`, `is_power_of_two_u64`, and `has_single_bit_set`.
- `struct rb_simple_node`, `rb_simple_search`, `rb_simple_search_first`, and `rb_simple_insert` implement simple rbtrees keyed by `bytenr`.
- Bitmap helpers are `bitmap_test_range_all_set` and `bitmap_test_range_all_zero`.

## Control Flow
The bio iteration macros initialize or use a `bvec_iter`, compute each block's physical address with `bio_iter_phys()`, and advance the iterator by the caller-provided block size. `bio_get_size()` walks all bvecs in a non-cloned bio to compute total byte length; `init_bvec_iter_for_bio()` builds a full-size iterator from that value.

Conditional wake helpers first check whether a wait queue has sleepers before calling `wake_up()`. The normal variant uses `wq_has_sleeper()` and includes the implied barrier; the `_nomb` variant assumes a preceding operation already supplied the needed barrier.

Simple rbtree helpers assume the containing structure starts with `struct rb_simple_node`. Search returns an exact bytenr match, search-first returns the first node at or after a bytenr, and insert delegates comparison to `rb_find_add()`.

## Dependencies
The header depends on kernel types, bitmaps, scheduling/wait queues, MM/page APIs, math64, rbtree, and bio APIs. It is header-only and designed for broad inclusion from Btrfs subsystems.

## Integration Points
- Compressed I/O and bio code use the bio sizing and iteration helpers.
- Ordered extent and allocation code use `has_single_bit_set()` to validate mutually exclusive flag groups.
- Wait-heavy subsystems use conditional wakeups to avoid unnecessary wakeups while preserving barrier rules.
- Any structure that uses bytenr as a sole index can embed `rb_simple_node` and reuse the rbtree helpers.
- Bitmap helpers support compact all-set/all-zero range checks without open-coded loops.

## Risks
- `bio_get_size()` is documented for non-cloned bios only; using it on cloned bios may produce incorrect sizes.
- `btrfs_bio_for_each_block*` assumes every folio in the bio covers at least one block.
- `cond_wake_up_nomb()` is only safe when a prior barrier is guaranteed by surrounding code.
- `rb_simple_node` must be at the start of the containing structure, matching the helper's `rb_entry()` assumptions.
- `mult_perc()` multiplies before dividing; callers must avoid inputs that overflow `u64`.

## Test/Build Signals
- Build coverage comes from broad Btrfs inclusion; type or macro issues surface quickly.
- Unit-style tests should cover simple rbtree exact/first search and duplicate insert behavior, bitmap range predicates, and 64-bit power-of-two checks.
- Bio helper behavior should be tested with multi-bvec bios, large folios, and block-size iteration.
- Concurrency tests around wait queues should distinguish the barrier and no-barrier conditional wake variants.
